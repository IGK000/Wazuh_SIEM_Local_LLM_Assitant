# Troubleshooting and Lessons Learned

## Overview

Building this AI-assisted Wazuh SIEM involved connecting several different components:

- Wazuh Manager and Wazuh Indexer running on the Linux host.
- The Wazuh MCP server running inside Docker.
- Open WebUI running in Docker.
- LM Studio running on a separate Windows machine.
- A locally hosted language model communicating with Wazuh through MCP tools.

Getting all of these components working together required troubleshooting Docker networking, API connectivity, authentication, TLS certificates, firewall rules, and model context limitations.

This document consolidates the problems encountered during development, their resolutions, and some additional troubleshooting recommendations for anyone recreating the project.

# 1. Problems Encountered During Development

## MCP Server Container Problems

**Problem: MCP container repeatedly restarting or failing to start**

During the initial setup, the MCP container was repeatedly restarting and eventually had to be removed and rebuilt.

**Resolution:**
- Reviewed Docker container logs to identify startup errors.
- Checked the Docker Compose configuration and environment variables.
- Rebuilt and restarted the container after correcting the configuration.

Useful commands:

```bash
docker ps -a
docker logs wazuh-main-server
docker compose config -q
docker compose up -d --build
```

**Lesson learned:** A container showing as created or running does not necessarily mean the application inside it is healthy. Check application health endpoints and logs rather than relying exclusively on Docker's container status.

## Port Conflicts

**Problem: MCP server port conflicted with existing services.**

The original port configuration needed to be changed because ports `3000` and `3001` were already being used by Open WebUI and Uptime Kuma.

**Resolution:**

The MCP server was moved to host port `3002`, while continuing to listen on port `3000` inside its container.

```yaml
ports:
  - "127.0.0.1:3002:3000"
```

The resulting configuration was:

| Service | Host port | Container port |
|---|---:|---:|
| Open WebUI | 3000 | 8080 |
| Wazuh MCP | 3002 | 3000 |

**Lesson learned:** Docker port mappings have two sides. The host port is not necessarily the same as the port used by other containers to communicate with the application.

## Wazuh Manager API Connectivity

**Problem: MCP could not initially reach the Wazuh Manager API.**

The Wazuh Manager was installed directly on the Linux host, while the MCP server was running inside Docker.

The container could not initially reach the API using the original host address configuration.

**Resolution:**

- Corrected the Wazuh API host configuration.
- Used the Docker host gateway mapping where appropriate.
- Added the following to the MCP service in Docker Compose:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

The Manager API was ultimately configured using the host's reachable LAN address and port `55000`.

**Lesson learned:** `localhost` inside a Docker container refers to that container, not the physical host. Services running on the host require a reachable host address or an appropriate Docker gateway configuration.

## Wazuh Manager TLS Verification

**Problem: Manager API health checks failed because of TLS certificate verification.**

The Wazuh API was using a self-signed certificate, which caused certificate verification errors when the MCP server attempted to connect.

**Resolution:**

The lab environment was configured to allow the self-signed certificate:

```dotenv
WAZUH_ALLOW_SELF_SIGNED=true
```

After correcting the certificate configuration, the Manager API connection succeeded.

**Lesson learned:** Certificate verification errors are different from network connectivity errors. Disabling verification can be useful in a controlled lab, but production deployments should use properly trusted certificates.

## Wazuh Indexer Connectivity

**Problem: MCP could reach the Manager API but the Indexer remained unhealthy.**

The Wazuh Indexer was listening on:

```text
127.0.0.1:9200
```

Because it was bound to loopback, the MCP container could not directly access it through the Docker network.

**Resolution:**

A `socat` TCP forwarding process was created on the Docker bridge gateway.

```bash
sudo socat TCP-LISTEN:9201,bind=172.19.0.1,reuseaddr,fork TCP:127.0.0.1:9200
```

This forwarded connections received on the Docker gateway's port `9201` to the Indexer's loopback address on port `9200`.

The MCP environment was updated:

```dotenv
WAZUH_INDEXER_HOST=172.19.0.1
WAZUH_INDEXER_PORT=9201
```

A UFW rule was also added to permit the Docker bridge traffic to the forwarding port.

The temporary forwarding process was later made persistent using a systemd service:

```text
/etc/systemd/system/wazuh-indexer-proxy.service
```

The service was enabled so it would start automatically.

**Lesson learned:** Services bound exclusively to loopback are not automatically accessible from Docker containers. A controlled forwarding path can provide access without changing the Indexer's original listening configuration.

## Indexer HTTP 401 During Connectivity Testing

**Problem: Testing the Indexer connection returned HTTP 401.**

An HTTP 401 response appeared during a connectivity test from the MCP container.

**Resolution:**

The response demonstrated that the request had reached the Indexer over the configured TCP/TLS path, but authentication was still required.

The connection was subsequently configured with the correct Indexer settings and credentials. The MCP health check eventually reported the Indexer as healthy.

**Lesson learned:** An HTTP 401 is not the same as a connection timeout. It generally means the service responded but did not accept the supplied authentication. Always distinguish network, TLS, and authentication failures.

## Docker Firewall Rules

**Problem: Docker bridge traffic was not reaching the Indexer forwarding port.**

Even after creating the forwarding process, firewall rules needed to permit traffic from the Docker network.

**Resolution:**

A UFW rule was added for the Docker bridge interface and subnet:

```bash
sudo ufw allow in on br-0b0836a0ea13 from 172.19.0.0/16 to 172.19.0.1 port 9201 proto tcp
```

The interface name and subnet are specific to the original deployment. They may be different on another machine.

**Lesson learned:** Docker networking and host firewall rules must be considered together. A correctly configured container network does not guarantee that host firewall rules will allow the traffic.

## Open WebUI and MCP Docker Networking

**Problem: Open WebUI could not initially communicate with the MCP container using its service name.**

The two containers were not initially connected to the same Docker network.

**Resolution:**

Open WebUI was connected to the MCP server's Docker network:

```bash
docker network connect wazuh-main-server_default open-webui
```

Connectivity was verified from inside the Open WebUI container:

```bash
docker exec open-webui curl -s http://wazuh-main-server:3000/health
```

The MCP endpoint was then configured in Open WebUI using:

```text
http://wazuh-main-server:3000/mcp
```

**Lesson learned:** Containers on separate Docker networks cannot automatically resolve or communicate with each other by container name. Connecting the required services to a shared network allows Docker DNS and container-to-container communication.

## MCP Authentication and Bearer Tokens

**Problem: Open WebUI needed a valid bearer token to authenticate with the MCP server.**

The MCP server was configured to use bearer authentication rather than allowing unauthenticated access.

The API key configured in the MCP `.env` file is not the same thing as the bearer access token required by Open WebUI.

**Resolution:**

A bearer token was generated using the MCP authentication endpoint:

```bash
cd ~/Wazuh-MCP-Server

curl -s -X POST http://127.0.0.1:3002/auth/token \
  -H 'Content-Type: application/json' \
  -d "{\"api_key\": \"$(grep '^MCP_API_KEY=' .env | cut -d= -f2-)\"}"
```

The returned access token was copied into the Bearer authentication field in Open WebUI.

The configured token lifetime was:

```dotenv
TOKEN_LIFETIME_HOURS=168
```

This corresponds to seven days.

**Lesson learned:** API keys and bearer tokens serve different purposes. If a token expires, generate a new one using the authentication endpoint and update the Open WebUI connection.

## LM Studio Context Limitations

**Problem: Wazuh tool calls exceeded the model's available context length.**

During testing with Qwen 3 8B, a tool request produced a prompt of approximately 13,000 tokens, exceeding the original 8,192-token context limit.

Some Wazuh queries could produce even larger prompts.

**Resolution:**

The model context length was increased to a little over 30,000 tokens after further testing.

This provided more room for tool responses and conversation history.

**Lesson learned:** Tool-using AI applications can consume significantly more context than ordinary conversations. Wazuh alerts, agent information, tool descriptions, and previous messages all contribute to the prompt.

Increasing context helps, but it also increases memory requirements. Model size, quantization, context length, and available VRAM all need to be considered together.

# 2. Additional Troubleshooting Recommendations

Some of the following issues were not necessarily encountered during this build, but are useful checks when recreating or maintaining the project.

## Docker and Service Checks

| Symptom | What to check |
|---|---|
| Container is constantly restarting | Inspect `docker logs` and verify environment variables. |
| Container is running but application is unavailable | Check the application's health endpoint and listening port. |
| Port already allocated | Run `sudo ss -tulpn` and check which service owns the port. |
| Container cannot resolve another service | Confirm both containers share a Docker network. |
| Changes to `.env` do not take effect | Recreate or restart the container after changing the configuration. |
| Compose configuration fails | Run `docker compose config -q` and inspect indentation and variable names. |

Useful commands:

```bash
docker ps -a
docker logs wazuh-main-server
docker network ls
docker network inspect wazuh-main-server_default
sudo ss -tulpn
```

## Wazuh API and Indexer Checks

| Symptom | What to check |
|---|---|
| Connection refused | Confirm the service is running and listening on the expected address and port. |
| Connection timeout | Check routing, Docker networking, firewall rules, and forwarding services. |
| HTTP 401 | Verify API credentials and authentication. |
| TLS certificate error | Check certificate trust and the configured TLS verification settings. |
| Manager healthy but Indexer unhealthy | Test the Indexer connection independently and verify its host, port, and credentials. |
| Indexer proxy stops working after reboot | Check the systemd service and its status. |

Useful commands:

```bash
sudo systemctl status wazuh-indexer-proxy
sudo journalctl -u wazuh-indexer-proxy -n 50
sudo systemctl restart wazuh-indexer-proxy
```

To inspect the Docker bridge configuration:

```bash
ip -br addr
docker network inspect wazuh-main-server_default
```

Remember that Docker network interface names, gateway addresses, and subnets can change between installations.

## Open WebUI and MCP Checks

| Symptom | What to check |
|---|---|
| MCP connection fails verification | Verify the URL, endpoint, and authentication method. |
| Open WebUI cannot reach MCP | Check shared Docker network connectivity. |
| MCP authentication fails | Generate a new bearer token and update the connection. |
| Tools are not available in chat | Confirm the MCP connection is enabled and the tools are selected for the chat/model. |
| Tools appear but calls fail | Check MCP logs, model compatibility, and context limitations. |
| MCP health endpoint works but tools fail | Verify authentication, tool permissions, and the specific tool response. |

Useful commands:

```bash
docker logs open-webui
docker logs wazuh-main-server
```

## LM Studio and Model Checks

| Symptom | What to check |
|---|---|
| Model fails to load | Check available VRAM, system RAM, and model quantization. |
| Model loads but is very slow | Check GPU offload and whether the CPU is handling part of the workload. |
| Open WebUI cannot reach LM Studio | Verify the Windows IP, API port, network access setting, and firewall. |
| Model does not appear in Open WebUI | Refresh the model list and verify the API base URL. |
| Tool calls produce poor results | Try a model with better tool-calling support. |
| Prompt exceeds context length | Increase context if memory allows, or reduce the amount of information returned by tools. |
| GPU runs out of memory | Reduce context length, use a smaller model, or select a more memory-efficient quantization. |

# 3. Lessons Learned

## Docker Networking Is More Complicated Than It First Appears

One of the biggest challenges was getting containers to communicate with services running both inside and outside Docker.

A container's `localhost` is not the same as the host's `localhost`. Docker networks, gateways, DNS resolution, port mappings, and firewall rules all influence whether services can communicate.

Understanding these concepts made it much easier to troubleshoot the project instead of repeatedly changing configuration settings without knowing why something failed.

## Separate Network, TLS, and Authentication Problems

A failed connection does not always mean the same thing.

During development, different errors pointed toward different problems:

- Timeouts indicated connectivity problems.
- TLS errors indicated certificate verification problems.
- HTTP 401 responses indicated that a service had responded but authentication was not accepted.

Learning to distinguish these errors made troubleshooting much more efficient.

## Local AI Requires Hardware and Context Planning

Running a model locally provides control over the model and its data, but available hardware places real limits on what can be run.

The RTX 3080 and Qwen 3 8B combination provided a useful starting point, but the original 8,192-token context limit was insufficient for some Wazuh tool calls.

A larger context can help, but it also consumes more memory. The best configuration depends on the model, quantization, GPU, system RAM, and the size of the tool responses.

## AI Tool Calling Is Different From Ordinary Chat

A model that can answer normal questions does not necessarily perform well when interacting with external tools.

The model must understand when to call a tool, provide the correct arguments, interpret the returned information, and communicate the results.

This makes model selection especially important for an AI-assisted SIEM. Experimenting with different models and evaluating their tool-calling behavior is just as important as comparing their ordinary chat responses.

## Documentation Is Part of the Project

Keeping track of configuration changes, network addresses, port mappings, authentication settings, and troubleshooting steps was important throughout development.

Documenting the actual solutions makes the project easier to reproduce, maintain, and explain to someone else.

It also prevents having to rediscover the same fixes when something breaks.

# 4. Final Project Takeaways

This project brought together several technologies that are often configured and managed independently:

- **Wazuh:** Security monitoring, agent management, and alert collection.
- **Docker:** Containerized deployment of the MCP server and Open WebUI.
- **MCP:** A standardized way for the AI application to access Wazuh tools.
- **Open WebUI:** The interface connecting the local model to external tools.
- **LM Studio:** Local model hosting and API access.
- **Linux networking:** Docker bridges, firewall rules, service forwarding, and systemd.

The most valuable part of the project was not simply getting the applications installed. It was learning how to connect them, troubleshoot failures across multiple layers, and build a working system from independently configured components.

The result is a local AI-assisted SIEM lab that demonstrates practical experience with security monitoring, Linux administration, container networking, API integration, authentication, and locally hosted AI models.

# 5. Acknowledgments

A big thank-you to the developers behind the **GenSec AI Wazuh MCP Server** project.

Their work on the Wazuh MCP integration provided the foundation for connecting Wazuh with an AI application through the Model Context Protocol. Rather than building the integration from scratch, this project builds upon their existing work and documents the additional configuration needed to run it in this particular homelab environment.

Original project:

[GenSec AI - Wazuh MCP Server](https://github.com/gensecaihq/Wazuh-MCP-Server)

This repository is intended to document my own implementation, configuration changes, troubleshooting process, and lessons learned while building an AI-assisted Wazuh SIEM.

Thanks to the developers and contributors who made the underlying project possible.
