# A self-hosted AI-powered SIEM assistant integrating Wazuh, Model Context Protocol (MCP), Open WebUI, and LM Studio.

This project explores the integration of locally hosted AI models with a Wazuh SIEM environment using the Model Context Protocol (MCP) maintained by [GenSec AI — Wazuh MCP Server](https://github.com/gensecaihq/Wazuh-MCP-Server).

The goal is to allow users to interact with their security monitoring environment through a conversational AI interface, query security events, investigate alerts, and retrieve information from Wazuh using natural language.

The project combines traditional SIEM monitoring with locally hosted AI inference to create an experimental AI-assisted security analysis environment.

---

## Project Overview

Traditional SIEM platforms provide extensive security monitoring capabilities, but investigating alerts and retrieving information often requires navigating dashboards, querying APIs, or manually reviewing events.

This project introduces a locally hosted AI assistant that can communicate with Wazuh through an MCP server.

Using Open WebUI as the interface and LM Studio for local AI inference, users can interact with Wazuh through natural language while keeping AI inference on their own hardware.

### Key Features

- Integration between Wazuh and an MCP server.
- Natural language interaction with SIEM data.
- Locally hosted LLM inference through LM Studio.
- Open WebUI conversational interface.
- Docker-based MCP server deployment.
- Authenticated communication with the Wazuh API.
- Connectivity between the MCP server and Wazuh Indexer.
- Self-hosted architecture without requiring a cloud-based LLM API.

## Architecture

The environment consists of four primary components:

| Component        | Purpose                                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| Wazuh            | SIEM platform responsible for security monitoring and event collection. |
| Wazuh MCP Server | Exposes Wazuh functionality to compatible AI clients through MCP.       |
| Open WebUI       | Provides the conversational interface and MCP client integration.       |
| LM Studio        | Hosts and serves locally running language models.                       |

### How It Works

1. The user submits a question through Open WebUI.
2. LM Studio provides local AI inference.
3. When necessary, the AI assistant invokes an available Wazuh MCP tool.
4. The MCP server communicates with the Wazuh Manager API or Indexer.
5. Retrieved information is returned to the AI assistant.
6. The assistant presents the results in a conversational format.

### Architecture Diagram 
![Wazuh AI SIEM Architecture](images/Wazuh_AI_SIEM_Architechture.png)




---

## Technologies Used

- **Wazuh:** Security monitoring and SIEM.
- **Model Context Protocol (MCP):** Standardized communication between AI applications and external tools.
- **Open WebUI:** Self-hosted AI interface.
- **LM Studio:** Local LLM inference and model management.
- **Docker / Docker Compose:** Container deployment and management.
- **Linux:** Host environment and service management.
- **socat:** TCP forwarding for Docker-to-host Indexer connectivity.

---

## Documentation

The following guides break down the individual components and explain how to reproduce the environment.

| Guide                                          | Description                                                   |
| ---------------------------------------------- | ------------------------------------------------------------- |
| [Architecture](architecture.md)           | System architecture and communication flow.                   |
| [Prerequisites](prerequisites.md)         | Required software, hardware, and configuration.               |
| [MCP Server Setup](mcp-setup.md)          | Deploying and configuring the Wazuh MCP server.               |
| [Docker Networking](docker-networking.md) | Container networking and Wazuh API/Indexer connectivity.      |
| [Open WebUI Setup](open-webui-setup.md)   | Connecting Open WebUI to the MCP server.                      |
| [LM Studio Setup](lm-studio-setup.md)     | Configuring local models and connecting the inference server. |
| [Troubleshooting](troubleshooting.md)     | Common problems, solutions, and lessons learned.              |

---

## Example Use Cases

Once configured, the assistant can be used to:

- Retrieve and summarize security alerts.
- Investigate critical events associated with individual endpoints.
- Query available Wazuh security information.
- Assist with interpreting security events.
- Reduce the need to manually navigate multiple SIEM interfaces.

*Actual capabilities depend on the MCP tools exposed to the connected AI model.*

---

## Security Considerations

This project is designed for self-hosted lab environments.

A few important considerations:

- Protect Wazuh API credentials and MCP bearer tokens.
- Never commit `.env` files, private keys, or authentication tokens.
- Restrict access to MCP and Wazuh API endpoints.
- Use appropriate firewall rules and network segmentation.
- Review MCP tool permissions before allowing AI-driven actions.
- Validate AI-generated security conclusions rather than treating them as authoritative.

Local AI inference does not automatically make the entire environment isolated or offline. Network exposure and external service connections should be reviewed separately.

---

## Project Goals

This project was built to explore the intersection of:

- Security Information and Event Management (SIEM).
- AI-assisted security analysis.
- Model Context Protocol integrations.
- Local LLM deployment.
- Docker networking and service integration.

It also serves as a practical demonstration of integrating existing security infrastructure with emerging AI tooling.

## Project Result
![Wazuh AI SIEM Architecture](images/OpenWebUI(Wazuh_AI_Zoomed_In).png)
This image shows the end result of a successful Wazuh MCP server setup using Docker, a local LLM in LM Studio, and OpenWebUI as an intermediary that connects it all together helping me identify the sources of alerts in my small homelab.


---

## Contributing

If you're interested in building a similar environment, improving the documentation, or experimenting with additional MCP integrations, contributions and suggestions are welcome.

Feel free to open an issue or submit a pull request.

---

## Disclaimer

This project is intended for educational, research, and homelab purposes. It is not a replacement for professional security monitoring or human security analysis.

Always review the security implications of exposing APIs and granting AI systems access to security infrastructure.
