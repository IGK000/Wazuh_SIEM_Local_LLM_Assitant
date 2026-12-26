# Architecture

This document describes the logical architecture and network paths used by the **Wazuh Local AI Assistant** homelab project.

The environment combines Wazuh, a Wazuh MCP server, Open WebUI, and LM Studio. Open WebUI provides the chat interface, LM Studio serves a locally hosted language model, and the MCP server exposes Wazuh tools to the AI client.

> **Important:** This is a lab-specific reference, not a universal deployment template. Docker addresses and host ports can differ between installations. Replace example or placeholder values with the values from your own environment before reproducing the setup.

## 1. High-level architecture

```mermaid
flowchart TB
    USER["User / Security Analyst"]
    WEB["Open WebUI<br/>Host port 3000 → container port 8080"]
    LM["LM Studio<br/>OpenAI-compatible local API<br/>Port 1234 by default"]
    MCP["Wazuh MCP Server<br/>Streamable HTTP<br/>Container port 3000"]
    MANAGER["Wazuh Manager<br/>API port 55000"]
    SOCAT["socat TCP forwarder<br/>172.19.0.1:9201"]
    INDEXER["Wazuh Indexer<br/>127.0.0.1:9200"]

    USER --> WEB
    WEB <-->|"LLM API requests"| LM
    WEB <-->|"MCP / Streamable HTTP<br/>authenticated connection"| MCP
    MCP -->|"Wazuh Manager API"| MANAGER
    MCP -->|"Indexer TCP connection"| SOCAT
    SOCAT -->|"forwards to localhost:9200"| INDEXER
```

### Component responsibilities

| Component | Role |
|---|---|
| **Wazuh Manager** | Receives and processes agent data, applies rules, and provides alert and management APIs. |
| **Wazuh Indexer** | Stores and indexes Wazuh data for searching and analysis. |
| **Wazuh MCP server** | Makes supported Wazuh operations available to an MCP-compatible AI client. |
| **Open WebUI** | Provides the user-facing chat interface and connects to the MCP server. |
| **LM Studio** | Runs the selected local language model and exposes an OpenAI-compatible API. |
| **Docker** | Runs the MCP server and Open WebUI containers in this deployment. |
| **socat** | Forwards a TCP connection from the Docker bridge gateway to the host's loopback-only Indexer listener. |

## 2. Request and response flow

A typical interaction follows this sequence:

1. The user asks a question in Open WebUI.
2. Open WebUI sends the conversation to the model served by LM Studio.
3. If the model determines that Wazuh data or an operation is needed, it requests an available MCP tool through Open WebUI.
4. The Wazuh MCP server authenticates the request and executes the supported tool.
5. The MCP server obtains the required information from the Wazuh Manager API and/or Wazuh Indexer.
6. The MCP tool result is returned to the AI client.
7. The model interprets the result and Open WebUI displays the response.

The model does not automatically have unrestricted access to the SIEM. Its available actions depend on the tools exposed by the MCP server and the permissions and configuration in place.

## 3. Network and port reference

The following values reflect the deployment details recorded during this project. Confirm them against the current Docker Compose file and service configuration before using them in another environment.

| Service / connection | Address or mapping | Notes |
|---|---|---|
| Open WebUI | Host `3000` → container `8080` | Browser access is through the host's published port. |
| Wazuh MCP server | Host `127.0.0.1:3002` → container `3000` | MCP container was published on the host loopback interface. |
| MCP container | `172.19.0.2` | Container address on the `wazuh-main-server_default` Docker network at the time of setup. |
| Docker bridge gateway | `172.19.0.1` | Gateway used for the Indexer forwarding workaround. |
| Wazuh Manager API | Port `55000` | The Manager API was configured to listen on `0.0.0.0:55000`; use the actual reachable host address in your environment. |
| Wazuh Indexer | `127.0.0.1:9200` | Indexer initially listened on the host loopback interface. |
| Indexer forwarding listener | `172.19.0.1:9201` | `socat` listened on the Docker bridge gateway and forwarded traffic to `127.0.0.1:9200`. |
| LM Studio API | Port `1234` by default | Confirm the server address and port in LM Studio. |

### Important: host ports versus container ports

A published Docker port has two sides. In this deployment, Open WebUI used host port `3000` and container port `8080`. The MCP server used host port `3002` and container port `3000`.

These are not interchangeable. A process inside a container must use an address it can reach from that container; `localhost` inside a container refers to that same container, not automatically to the Docker host or another container.

The MCP host mapping was bound to `127.0.0.1`, so it was not intended to expose the MCP service directly on every host network interface. The route used by Open WebUI must match the actual Docker networking and MCP connection configuration.

## 4. Wazuh Indexer connectivity workaround

One of the main integration issues was that the Wazuh Indexer initially listened only on the host's loopback address:

```text
127.0.0.1:9200
```

The MCP container could not reach that host loopback listener by addressing the host through the Docker bridge. To provide a narrowly scoped TCP forwarding path, `socat` was configured to listen on the Docker bridge gateway and forward connections to the Indexer:

```text
MCP container
    |
    | TCP to 172.19.0.1:9201
    v
Docker bridge gateway / host listener
    |
    | socat forwards the TCP connection
    v
127.0.0.1:9200
    |
    v
Wazuh Indexer
```

The forwarding command used during setup was:

```bash
socat TCP-LISTEN:9201,bind=172.19.0.1,reuseaddr,fork TCP:127.0.0.1:9200
```

A systemd service was subsequently created so the forwarding process would persist across reboots.

This is a deployment-specific workaround. It assumes the Docker bridge gateway remains `172.19.0.1` and that the Indexer remains available on `127.0.0.1:9200`. If either address changes, update the listener, service, and MCP Indexer configuration accordingly.

For the full implementation and troubleshooting steps, see [Docker Networking](docker-networking.md).

## 5. Security boundaries and considerations

This project is intended for a controlled homelab environment. Before adapting it to another network:

- Keep Wazuh API credentials, MCP bearer tokens, and private keys out of source control.
- Do not publish real secrets in screenshots, diagrams, example files, or command output.
- Restrict access to the MCP endpoint and Wazuh APIs with appropriate network controls.
- Bind services to the narrowest interface that supports the intended clients.
- Review the permissions and capabilities of every MCP tool made available to the model.
- Treat model-generated interpretations as assistance, not as verified incident conclusions.
- Remember that local model inference does not, by itself, make every service or network connection offline or private.

Use placeholders such as `<WAZUH_HOST_IP>` in public documentation instead of publishing private LAN addressing unless there is a clear reason to disclose the lab subnet.

## 6. Reproducing the architecture

The exact configuration depends on the versions and network layout in the target environment. A reader recreating this project should:

1. Have a functioning Wazuh Manager and Indexer deployment.
2. Deploy the Wazuh MCP server and configure its Manager API and Indexer connections.
3. Confirm the MCP server health endpoints report healthy dependencies.
4. Configure Open WebUI to connect to the MCP endpoint using the correct address reachable from its runtime environment.
5. Configure Open WebUI to use the LM Studio OpenAI-compatible API.
6. Test a simple MCP query and verify that the result corresponds to data in Wazuh.

See the other guides in the repository for component-specific instructions.

---

**Documentation note:** This diagram describes the logical data flow. For exact addresses, port bindings, environment variables, and service commands, use the configuration and troubleshooting guides alongside the deployment's current configuration files.
