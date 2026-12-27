# Docker Networking – Wazuh MCP Integration

This guide documents the networking configuration and troubleshooting required to connect the Wazuh MCP server to a bare-metal Wazuh installation and a separate Open WebUI deployment.

The main networking challenge was allowing a Docker container to communicate with services running directly on the Linux host, particularly the Wazuh Manager API and Wazuh Indexer.

The original configuration had the Wazuh Indexer listening exclusively on localhost (`127.0.0.1:9200`), preventing Docker containers from accessing it directly. We resolved this using Docker bridge networking, UFW firewall rules, and a persistent `socat` forwarding service.

## 1. Understanding the network architecture

This project uses multiple independently running services:

- **Wazuh Manager:** Installed directly on the Linux host.
- **Wazuh Indexer:** Installed directly on the Linux host.
- **Wazuh MCP Server:** Runs inside Docker.
- **Open WebUI:** Runs in a separate Docker deployment.
- **LM Studio:** Runs on a separate Windows machine and provides the local language model.

The MCP container needs to communicate with both the Wazuh Manager API and the Indexer. Open WebUI also needs to communicate with the MCP container.

The final networking arrangement:

```text
                    Windows PC
                 ┌───────────────┐
                 │   LM Studio   │
                 │ Local LLM     │
                 └───────┬───────┘
                         │
                         │ OpenAI-compatible API
                         │
                 ┌───────▼───────┐
                 │  Open WebUI  │
                 │  Docker      │
                 └───────┬───────┘
                         │
                         │ MCP / Streamable HTTP
                         │
              ┌──────────▼──────────┐
              │   Wazuh MCP Server  │
              │   Docker            │
              │   172.19.0.2        │
              └──────────┬──────────┘
                         │
                Docker Bridge Network
                   172.19.0.0/16
                         │
              ┌──────────▼──────────┐
              │  Docker Gateway     │
              │  172.19.0.1         │
              └──────────┬──────────┘
                         │
                  Port 9201
                         │
              ┌──────────▼──────────┐
              │       socat         │
              │   Port Forwarding   │
              └──────────┬──────────┘
                         │
                  127.0.0.1:9200
                         │
              ┌──────────▼──────────┐
              │   Wazuh Indexer     │
              │   Linux Host        │
              └─────────────────────┘

         Wazuh Manager API
         192.168.x.x:55000
         Accessible from MCP container
```

The diagram illustrates the main Indexer forwarding path. The Manager API uses a separate connection directly to the host's reachable address.

## 2. Identifying Docker networks and bridge interfaces

Before configuring firewall rules, you need to identify which Docker network your MCP container uses.

Docker creates virtual network interfaces called bridges. These bridges allow containers to communicate with one another and reach the host.

### List Docker networks

```bash
docker network ls
```

Our MCP deployment used:

```text
wazuh-main-server_default
```

### Inspect the network

```bash
docker network inspect wazuh-main-server_default
```

This displays the network configuration, including:

- Network subnet
- Gateway address
- Connected containers
- Container IP addresses

Our final network configuration was:

| Component      | Address         |
| -------------- | --------------- |
| Docker subnet  | 172.19.0.0/16   |
| Docker gateway | 172.19.0.1      |
| MCP container  | 172.19.0.2      |
| Indexer proxy  | 172.19.0.1:9201 |

### Identify the Linux bridge interface

Docker creates a Linux network interface corresponding to its bridge network.

To identify the interface:

```bash
ip -br addr
```

You can also inspect Docker's network ID:

```bash
docker network inspect -f '{{.Id}}' wazuh-main-server_default
```

The first 12 characters of the network ID normally correspond to the bridge interface name:

```text
br-xxxxxxxxxxxx
```

You can identify the exact interface using:

```bash
ip link show
```

Our bridge interface was:

```text
br-0b0836a0ea13
```

**Important:** Docker bridge names, subnets, and gateway addresses can differ between installations. Always inspect your own network before copying firewall rules.

## 3. Allowing Docker traffic through UFW

The next problem was that the Docker container could not communicate with the Indexer proxy through the host firewall.

We needed to allow incoming traffic from the MCP Docker bridge network to the host's Docker gateway on port 9201.

The UFW rule we used was:

```bash
sudo ufw allow in on br-0b0836a0ea13 from 172.19.0.0/16 to 172.19.0.1 port 9201 proto tcp
```

Breaking down the command:

| Parameter            | Purpose                                           |
| -------------------- | ------------------------------------------------- |
| `allow in`           | Allows incoming traffic                           |
| `on br-0b0836a0ea13` | Restricts the rule to the Docker bridge           |
| `from 172.19.0.0/16` | Allows traffic originating from the Docker subnet |
| `to 172.19.0.1`      | Restricts the destination to the gateway          |
| `port 9201`          | Allows access to the Indexer proxy                |
| `proto tcp`          | Uses TCP                                          |

Check the firewall rules:

```bash
sudo ufw status numbered
```

**Note:** This rule is specific to our Indexer proxy. If your Manager API is also blocked by your host firewall, you will need to investigate and allow the appropriate traffic to port 55000 separately. Do not assume that the Indexer rule automatically allows Manager traffic.

## 4. The Wazuh Indexer connectivity problem

Our Wazuh Indexer was configured to listen on:

```text
127.0.0.1:9200
```

This means the Indexer only accepted connections originating from the host's own loopback interface.

The MCP container could not connect directly to that address because `127.0.0.1` inside a Docker container refers to the container itself, not the Linux host.

We needed a way for Docker containers to access the Indexer without changing its original listening configuration.

### The solution: socat

We used `socat` to create a TCP forwarding service.

The forwarding arrangement was:

```text
Docker container
      |
      v
172.19.0.1:9201
      |
      v
socat
      |
      v
127.0.0.1:9200
      |
      v
Wazuh Indexer
```

Install socat if it is not already available:

```bash
sudo apt install socat
```

Run the forwarding command:

```bash
sudo socat TCP-LISTEN:9201,bind=172.19.0.1,reuseaddr,fork TCP:127.0.0.1:9200
```

Explanation:

- `TCP-LISTEN:9201`: Listens for incoming TCP connections on port 9201.
- `bind=172.19.0.1`: Binds the listener to the Docker gateway.
- `reuseaddr`: Allows the address to be reused.
- `fork`: Creates a separate process to handle incoming connections.
- `TCP:127.0.0.1:9200`: Forwards connections to the original Indexer address.

This allows Docker containers to reach the Indexer through the host's Docker gateway without changing the Indexer's original localhost binding.


The MCP server now communicates with the forwarding service rather than attempting to access the Indexer's localhost address directly.

## 5. Making socat persistent with systemd

Running socat manually is not ideal because the forwarding process would stop if the terminal closed or the process terminated.

We therefore created a systemd service to automatically manage the forwarding process and restart it if it failed.

Create the service file:

```bash
sudo nano /etc/systemd/system/wazuh-indexer-proxy.service
```

Add the following configuration:

```ini
[Unit]
Description=Wazuh Indexer Docker Proxy
After=docker.service
Wants=docker.service

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP-LISTEN:9201,bind=172.19.0.1,reuseaddr,fork TCP:127.0.0.1:9200
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Save and exit.

### Enable and start the service

Reload systemd so it recognizes the new service:

```bash
sudo systemctl daemon-reload
```

Enable the service and start it immediately:

```bash
sudo systemctl enable --now wazuh-indexer-proxy
```

Check its status:

```bash
sudo systemctl status wazuh-indexer-proxy
```

You should see:

```text
Active: active (running)
```

The service will now start automatically during boot and restart if the process exits.

**Important:** This service uses the Docker gateway address from our original deployment. If your Docker network changes, update the bind address and firewall rule accordingly.

## 6. Testing Docker-to-Indexer connectivity

Before restarting the MCP server, I tested whether the container could reach the Indexer forwarding service.

Run:

```bash
docker exec wazuh-main-server curl -sk -o /dev/null -w "HTTP %{http_code}\n" --connect-timeout 10 https://172.19.0.1:9201
```

My test returned:

```text
HTTP 401
```

This was actually a good sign.

An HTTP 401 response means the connection reached the Indexer and received an HTTP response, but authentication was not supplied or accepted. It confirmed that the network and TLS connection were working, although it did not independently verify valid credentials.

The MCP server could then authenticate using the Indexer credentials configured in its `.env` file.

## 7. Connecting the Wazuh Manager API

The Wazuh Manager API was already listening on port 55000.

Our Manager API address was:

```text
192.168.x.x:55000
```

The MCP server needed to reach this address from inside Docker.

Which is why I also added a host-gateway mapping to the MCP service in `compose.yml`:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

This allows the container to resolve `host.docker.internal` to the Docker host gateway.

In our deployment, the Manager connection was configured using the host's reachable Manager address:

```dotenv
WAZUH_HOST=192.168.x.x
WAZUH_PORT=55000
```

The Manager API also used a self-signed certificate, so we configured:

```dotenv
WAZUH_ALLOW_SELF_SIGNED=true
```

This allowed the MCP server to communicate with the Manager API without rejecting the lab certificate.

**Security note:** Disabling certificate verification is appropriate only for a controlled lab using certificates you understand and trust. For production, configure proper certificate validation.

## 8. Connecting Open WebUI to the MCP server

OpenWebUI and the Wazuh MCP server were deployed as separate Docker services.

The MCP server was published on the host using:

```text
127.0.0.1:3002 -> container port 3000
```

However, Open WebUI needed to communicate with the MCP container directly through Docker networking.

The MCP endpoint used by Open WebUI was:

```text
http://wazuh-main-server:3000/mcp
```

The important distinction is that Open WebUI uses the container's internal port 3000 rather than the host's published port 3002.

For this hostname to resolve, Open WebUI must share a Docker network with the MCP container or have another valid network route and DNS configuration.

You can inspect the MCP network using:

```bash
docker network inspect wazuh-main-server_default
```

Check whether the Open WebUI container appears under the network's connected containers.

If it does not, connect the existing Open WebUI container to the MCP network:

```bash
docker network connect wazuh-main-server_default OPEN_WEBUI_CONTAINER_NAME
```

Replace the placeholder with the actual Open WebUI container name.

You can identify the container using:

```bash
docker ps
```

Once both containers share the network, Open WebUI can reach the MCP server through its Docker service/container name.

Authentication is configured separately in Open WebUI using the bearer access token generated through the MCP server's authentication endpoint. See `openwebui-setup.md` for the authentication and client configuration steps.

## 9. LM Studio connectivity

LM Studio was installed on a separate Windows machine and provided the local language model.

It was not deployed inside the MCP Docker network.

The connection arrangement was:

1. LM Studio loads and serves the local language model.
2. LM Studio exposes an OpenAI-compatible API.
3. Open WebUI connects to that API as its model provider.
4. Open WebUI sends prompts to the model and makes MCP tools available to it.
5. The model can request Wazuh data through the MCP server.

The MCP server does not communicate directly with LM Studio. Open WebUI acts as the intermediary between the model and the MCP tools.

The Windows machine must be reachable from the Open WebUI host, and LM Studio's API must be configured to accept the connection from that host.

The exact API address depends on the Windows machine's LAN IP and LM Studio server configuration.

## 10. Final verification

After completing the networking changes, restart the MCP deployment:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

Check the MCP readiness endpoint:

```bash
curl -s http://127.0.0.1:3002/ready
```

The final successful result reported the following healthy components:

- Wazuh Manager
- Wazuh Indexer
- Memory
- MCP

You can also inspect the service logs:

```bash
docker compose logs -f
```

Check the socat systemd service independently:

```bash
sudo systemctl status wazuh-indexer-proxy
```


## 11. Troubleshooting and lessons learned

| Problem                                             | Resolution                                                                               |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| MCP Indexer health check failed                     | Corrected Indexer host and port in `.env`                                                |
| MCP container could not resolve Open WebUI endpoint | Required Docker network connectivity between the services                                |
| MCP authentication failed in Open WebUI             | Used a valid bearer access token(More about this in[Open WebUI Setup](openwebui-setup.md)|
| Manager TLS verification failed                     | Configured the lab's self-signed certificate setting                                     |
| MCP could not reach Indexer                         | Created a socat forwarding path                                                          |
| Docker traffic was blocked                          | Added a UFW rule for the Docker bridge                                                   |

The biggest takeaway from this deployment was that running Wazuh and the MCP server on the same physical machine does not automatically make their services accessible to each other.

Docker networking introduces separate network namespaces, interfaces, routing, and firewall considerations. Understanding how the container communicates with the host was necessary to make the integration work reliably.

---

**Related documentation:**

- [MCP Server Setup](mcp-setup.md) – Repository deployment, environment variables, Compose configuration, and initial installation.
- [Open WebUI Setup](openwebui-setup.md) – Bearer token generation, authentication, and MCP client integration.ld not reach Manager API


