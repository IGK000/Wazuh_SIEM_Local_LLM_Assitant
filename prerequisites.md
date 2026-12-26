# Prerequisites

Before building the Wazuh Local AI Assistant, you'll need an existing Wazuh environment, a machine capable of running a local language model, and the software required to connect everything together.

This project was built and tested in a self-hosted homelab environment. Hardware requirements will vary depending on the language model, context size, and available system resources.

## 1. Required Software

The following components are needed:

| Software                    | Purpose                                                                      |
| --------------------------- | ---------------------------------------------------------------------------- |
| **Wazuh**                   | Existing SIEM installation with a functioning Manager and Indexer.           |
| **Docker / Docker Compose** | Used to deploy and manage the Wazuh MCP server.                              |
| **Open WebUI**              | Provides the conversational interface for interacting with the AI assistant. |
| **LM Studio**               | Runs locally hosted language models and provides an OpenAI-compatible API.   |
| **Linux**                   | Host environment used for the MCP deployment and networking configuration.   |

### Wazuh Requirements

A functioning Wazuh installation is required before proceeding.

You should have:

- A working Wazuh Manager.
- A functioning Wazuh Indexer.
- Access to the Wazuh Manager API.

This guide focuses on integrating the AI assistant with an existing Wazuh installation rather than installing Wazuh itself.

## 2. Hardware Requirements

One of the most important considerations is the hardware used to run the local language model.

The MCP server and Open WebUI are relatively lightweight compared to local LLM inference. The GPU and available system memory will have a much greater impact on model selection and performance.

### GPU Recommendations

A dedicated GPU with sufficient VRAM is recommended for running local language models.

For this project, I used an **NVIDIA RTX 3080 with 10GB of VRAM**.

Your results will vary depending on:

- GPU model and available VRAM.
- System RAM.
- Model size and quantization.
- Context window configuration.

A GPU with more VRAM will generally provide more flexibility when running larger models and context windows.

**You do not necessarily need a high-end GPU.** Smaller quantized models can run on more modest hardware, although performance and available context capacity may be limited.

A smaller model with sufficient context capacity may be more useful for this particular project than a larger model that cannot accommodate the required context.

## 3. Local LLM Requirements

The language model is responsible for interpreting user questions and deciding when to invoke available Wazuh MCP tools.

One important consideration is the model's **context window**.

MCP tool definitions, conversation history, and tool responses all consume context. If the available context is too small, the model may fail to load or properly invoke MCP tools.

### Model Used During Testing

The configuration used during my testing included:

| Component      | Configuration        |
| -------------- | -------------------- |
| Model          | Qwen 3.5 8B Instruct |
| Model hosting  | LM Studio            |
| GPU            | NVIDIA RTX 3080      |
| VRAM           | 10GB                 |
| Context window | 30,000+ tokens       |

*Hardware and model configurations are provided as a reference. Other models and configurations may work differently.*

### Context Window Considerations

During testing, I encountered problems where the model's context window was too small to accommodate the Wazuh MCP tools.

Some symptoms included:

- MCP tools failing to load.
- Tool calls failing before execution.
- Errors indicating that the context size needed to be increased.
- Requests exceeding the configured context limit.

Increasing the context window resolved these issues in my testing.

For this reason, I recommend experimenting with a context window of approximately 30,000 tokens or higher if your hardware and selected model support it.

**Important:** A larger context window requires additional memory. Increasing the context size does not automatically improve performance, and the available VRAM, system RAM, model quantization, and runtime configuration all matter.

If you have limited hardware, consider using a smaller model with a larger supported context window rather than trying to run a larger model with insufficient context.

## 4. Networking Requirements

The components must be able to communicate with one another.

You should have a basic understanding of:

- IP addressing and subnetting.
- Docker bridge networking.
- TCP ports and service bindings.
- API authentication.
- Linux firewall configuration.

The project uses several network connections, including:

- Open WebUI communicating with the MCP server.
- Open WebUI communicating with LM Studio.
- MCP communicating with the Wazuh Manager API.
- MCP communicating with the Wazuh Indexer.

The Indexer connectivity configuration required an additional TCP forwarding workaround using `socat`, which is explained in the [Docker Networking](docker-networking.md) guide.

## 5. Recommended Knowledge

You don't need to be an expert in every technology involved, but familiarity with the following will make the process considerably easier:

- Basic Linux command-line administration.
- Docker and Docker Compose.
- Wazuh administration.
- Basic networking concepts.
- REST APIs and authentication.
- Local LLM deployment.

Some troubleshooting will be necessary, particularly when configuring Docker networking, Linux Firewall, and model context limits.
