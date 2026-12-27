# Wazuh MCP Server Setup

This guide documents how the Wazuh MCP server was deployed and connected to a locally hosted AI assistant in this project.

The MCP server itself is maintained by **GenSec AI**. This project uses their existing implementation and documents the additional configuration and troubleshooting needed to connect it to a separate Open WebUI + LM Studio setup.

> **Upstream project:** [GenSec AI — Wazuh MCP Server](https://github.com/gensecaihq/Wazuh-MCP-Server)  
> Please visit the upstream repository for the latest code, supported configuration, releases, security notes, and official instructions. The steps below describe this project's tested setup and may differ from newer upstream releases.

## 1. What we're building

The Wazuh MCP server acts as the bridge between an MCP-compatible AI client and Wazuh. It does not run the language model itself.

This project uses the following arrangement:

- **Wazuh:** Existing bare-metal Wazuh Manager and Indexer.
- **Wazuh MCP Server:** Runs in Docker and exposes Wazuh tools over MCP using Streamable HTTP.
- **Open WebUI:** Separate Docker deployment; acts as the chat interface and MCP client.
- **LM Studio:** Runs the local language model and exposes an OpenAI-compatible API to Open WebUI.

The model runs through LM Studio. When a question requires SIEM data, Open WebUI allows the model to call tools exposed by the Wazuh MCP server.

This is different from deploying a complete model-serving stack inside the MCP project's own Compose file. We kept LM Studio and Open WebUI as their own services and integrated the MCP server into that existing setup.

## 2. Upstream repository and credit

The MCP implementation used for this project is:

**[https://github.com/gensecaihq/Wazuh-MCP-Server](https://github.com/gensecaihq/Wazuh-MCP-Server)**

The deployment used the `5.1.1` version of the project, built locally as the Docker image `wazuh-main-server:5.1.1`.

The upstream project provides several deployment and client-integration options. For this homelab, the chosen approach was the local-model architecture: Open WebUI as the MCP client, with LM Studio providing local inference. The MCP server and local model were separate services.

Useful upstream documentation:

- [Upstream README and Docker deployment](https://github.com/gensecaihq/Wazuh-MCP-Server)
- [Upstream Local LLM guide](https://github.com/gensecaihq/Wazuh-MCP-Server/blob/main/docs/LOCAL_LLM.md)
- [Upstream configuration reference](https://github.com/gensecaihq/Wazuh-MCP-Server/blob/main/docs/configuration.md)
- [Upstream operations guide](https://github.com/gensecaihq/Wazuh-MCP-Server/blob/main/docs/OPERATIONS.md)

The upstream documentation evolves. If a setting or command in this project differs from the current upstream guide, check the documentation for the exact release you are installing.

## To get started with the setup you will need to git clone the MCP server on your Linux machine and change directory into it:

```bash
#make sure you are in the directory that you want it to run from
git clone https://github.com/alokemajumder/Wazuh-MCP-Server.git
cd Wazuh-MCP-Server
```


## 3. Deployment approach

Wazuh was already installed directly on the Linux host. Open WebUI was also already running in Docker on port `3000`, so the MCP server was added as a separate Docker service rather than replacing the existing environment.

During setup, the host ports `3000` and `3001` were already in use for OpenWebUI and another container I am using with Docker. We therefore published the MCP server on host port `3002`, while leaving the server listening on port `3000` inside its container.

The important distinction:
- .env sets MCP_PORT=3002.
- Compose uses that value for the host-side port mapping.
- The container application continues listening on 3000.
- extra_hosts addition in the compose.yml file  allows the container to resolve `host.docker.internal` to the Docker host gateway.

The resulting port mapping was:

```text
Host:       127.0.0.1:3002
Container:  0.0.0.0:3000
```

The container was named `wazuh-main-server` and used the local image tag `wazuh-main-server:5.1.1`.

> Docker port mappings have a host side and a container side. The host port was changed to avoid a conflict; the MCP application inside the container continued to use port `3000`.

## 4. Environment configuration

The upstream project uses an `.env` file for deployment-specific values. We configured the Wazuh connection and bearer authentication there.

The important settings used in this deployment included:

```dotenv
# Wazuh Manager API
WAZUH_HOST=192.168.x.x 
#^I chose to run my Wazuh installation bare metal if you have it inside docker your setup will be different and this guide will not work for you^
WAZUH_USER=wazuh-wui
WAZUH_PASS="your wazuh-wui password"
WAZUH_PORT=55000
WAZUH_ALLOW_SELF_SIGNED=true

WAZUH_INDEXER_HOST=172.19.x.x
WAZUH_INDEXER_PORT=9201
WAZUH_INDEXER_USER=admin
WAZUH_INDEXER_PASS="your admin password"
WAZUH_INDEXER_SSL=true
WAZUH_INDEXER_VERIFY_SSL=false

# MCP server
MCP_HOST=127.0.0.1
MCP_PORT=3002

# Authentication
AUTH_MODE=bearer
AUTH_SECRET_KEY=<GENERATE_A_UNIQUE_SECRET>
TOKEN_LIFETIME_HOURS=168
MCP_API_KEY=<GENERATE_A_UNIQUE_API_KEY>
MCP_API_KEY_SCOPES=wazuh:read
ALLOWED_ORIGINS=http://localhost:3000
Toolsets: "take some of these out and add the ones you need or want to use if you are running a small context under about 30k on you local LLM"
```

In order to generate the `AUTH_SECRET_KEY` and the `MCP_API_KEY` you will use these commands in your Linux Terminal:

```yaml
#AUTH_SECRET_KEY
openssl rand -hex 32
#MCP_API_KEY
python3 -c "import secrets; print('wazuh_' + secrets.token_urlsafe(32))"
```

The Compose configuration kept the application port inside the container at `3000` and mapped the host's `3002` to it. The service also needed a host-gateway entry so that the container could resolve `host.docker.internal` add this to your `compose.yml` file under the `wazuh-main-server` service not at the top or bottom of the file. YAML indentation matters.:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

In order to recreate what I've done and avoid conflicts with external ports in case you have other Docker containers on ports `3000` and `3001` you need to add this port mapping in `compose.yml` file :

```yaml
ports:
      - "${MCP_BIND:-127.0.0.1}:${MCP_PORT:-3000}:3000"
environment:
      MCP_PORT: 3000
```


### Authentication notes

We selected bearer authentication rather than disabling authentication.

The setup used:

- `AUTH_MODE=bearer`
- A generated `AUTH_SECRET_KEY`
- A generated `MCP_API_KEY`
- `MCP_API_KEY_SCOPES=wazuh:read`

The read-only scope was selected for this assistant integration. It limits the API key to the read scope supported by the server. Do not grant write or active-response permissions unless you understand the consequences and deliberately need them.

The MCP API key is not necessarily the same value that should be pasted into an MCP client's Bearer-token field. In this setup, the API key was exchanged for a bearer access token using the server's token endpoint. Follow the token flow documented for the version you install. In my case I had to run this command in order to get the API key to paste into the OpenWebUI

## 5. Build and start the container

After editing the environment and Compose configuration, validate the Compose file before starting the service:

```bash
docker compose config -q
```

Then build and start the MCP server:

```bash
docker compose up -d --build
```

Check that the container is running:

```bash
docker ps
```

For this deployment, the expected published port was:

```text
127.0.0.1:3002->3000/tcp
```

The container image was built locally with the tag:

```text
wazuh-main-server:5.1.1
```

## 6. Verify MCP server health

The server provides health and readiness endpoints. From the host, the published port in this setup was `3002`.

For example:

```bash
curl http://127.0.0.1:3002/health
curl http://127.0.0.1:3002/ready
```

The health endpoint checks whether the process is running. The readiness endpoint is more useful for integration troubleshooting because it reports whether the server's dependencies are reachable.

During our setup, we worked through several readiness problems:

1. The Manager API was initially unreachable from the container.
2. The host-gateway mapping was added so the container could resolve the host.
3. TLS verification then needed to be configured for the lab's Wazuh certificate.
4. The Manager connection became healthy.
5. The Indexer still needed a separate connectivity workaround, documented in [Docker Networking](docker-networking.md).
6. After the Indexer path was corrected, the MCP server reported healthy dependencies.

A running container alone does not prove that the Manager and Indexer connections work. Check readiness and the container logs before moving on.

Useful commands:

```bash
docker compose ps
docker compose logs -f
```

## 6. What was learned

The integration required more than simply starting the MCP container:

- Existing host port conflicts meant the MCP service needed a different published host port.
- The Compose environment and container port needed to be kept distinct.
- The container needed a route to the host's Wazuh Manager API.
- The Manager's TLS certificate settings had to match the lab environment.
- The Indexer was bound to host loopback, so a separate forwarding path was required for Docker access.
- Open WebUI needed a reachable MCP endpoint and a valid bearer access token.
- The local model needed enough context capacity to load and use the MCP tools.

These details are documented separately so readers can understand not only the final arrangement, but also why the additional configuration was necessary.

## 7. Acknowledgment

A big thank-you to **GenSec AI** for developing and maintaining the [Wazuh MCP Server](https://github.com/gensecaihq/Wazuh-MCP-Server).

This project does not reimplement their MCP server. It documents my deployment of their project in a local AI homelab, including the additional configuration, Docker networking, authentication, and troubleshooting needed to connect it with Open WebUI and LM Studio.

If you find this integration useful, please visit the upstream repository, read their documentation, and consider giving the maintainers a star or contributing improvements directly.

---

**Next:** [Docker Networking](docker-networking.md) explains the Manager/Indexer connectivity issues with the MCP Server and the `socat` forwarding workaround used during this deployment.
