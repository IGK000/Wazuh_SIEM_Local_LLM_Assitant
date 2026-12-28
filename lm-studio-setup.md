# LM Studio Setup

## Overview

LM Studio is used to run the local language model (LLM) that powers the AI assistant. Instead of relying on a cloud-based AI provider, the model runs locally on a separate computer with a dedicated GPU.

In this project, LM Studio hosts the model and exposes an API that Open WebUI can connect to. Open WebUI then provides the chat interface used to interact with the Wazuh MCP server.

## 1. Download and Install LM Studio

1. Visit the official [LM Studio download page](https://lmstudio.ai/download).
2. Download the installer for your operating system.
3. Run the installer and launch LM Studio.
4. Allow the application to complete its initial setup.

LM Studio is available for Windows, macOS, and Linux.

Official documentation: [LM Studio Getting Started](https://lmstudio.ai/docs/app/basics)

## 2. Find and Download a Model

LM Studio includes a model browser that lets you search for and download models directly from the application.

1. Open LM Studio.
2. Navigate to the **Discover** tab.
3. Use the search bar to search for a model. For this project, I used:

   `Qwen 3 8B`

4. Review the available model results and select a compatible version.
5. Check the model's file size and quantization before downloading.
6. Click **Download** and wait for the download to finish.

### Choosing a model

The model you can run depends heavily on your available hardware, especially GPU VRAM.

I used an **NVIDIA RTX 3080 with 10 GB of VRAM** and selected `Qwen 3 8B` as a balance between model size and available hardware.

You do not necessarily need the same GPU or model. Experiment with different model sizes and quantizations based on your hardware:

- Smaller models generally require less VRAM and can be easier to run.
- Larger models may provide stronger results but require more memory and processing power.
- Quantized models use less memory than their full-precision counterparts, often with some trade-off in output quality.

For example, a smaller 3B–4B model may be a reasonable starting point on a GPU with limited VRAM. A 7B–9B model may be a better fit for some mid-range GPUs, depending on quantization and context length. Larger models may require more VRAM or offloading some work to system RAM.

**Tip:** Do not choose a model based only on its parameter count. Check the estimated memory requirements in LM Studio and test its performance on your own hardware.

## 3. Load the Model

Once the model has downloaded:

1. Navigate to the **Chat** tab.
2. Open the model selection menu at the top of the window.
3. Select the model you downloaded.
4. Review the model loading settings before loading it.

The model loader allows you to adjust settings such as GPU offload and context length.

### GPU offload

GPU offload controls how much of the model is loaded into GPU memory.

- More GPU offload generally improves inference performance when the model fits in VRAM.
- If the model does not fit entirely in VRAM, some processing may be handled by system RAM and the CPU.
- CPU offloading can make responses considerably slower.

Start with the default or automatic GPU settings and experiment if you encounter memory limitations.

## 4. Increase the Context Length

Context length determines how much information the model can consider in a conversation, including previous messages, system instructions, and tool information.

This is particularly important for an AI-assisted SIEM because Wazuh tool calls can return large amounts of information.

The initial context setting was too small for some of the Wazuh tool requests. I increased the context length from **8,192 to 16,384 tokens** to give the model more room to process tool responses.

To change it:

1. Get to the Library tab click on the model you want to use and click Load Model.
2. Find **Context Length**.
3. Increase the value from `8192` to `30,000+`.
4. Check to see if you go over your GPU VRAM in the top right try to keep the full model loaded in to VRAM.
5. I had to keep it `under 8GB total` or else it would take a really long time to repond `even though I have a 10GB VRAM GPU`.
6. After changing the context size click Load Model again and your model should be loaded.

**Important:** Increasing context length also increases memory usage. A larger context does not automatically mean better performance. If the model runs out of VRAM or becomes too slow, try a smaller context length or a smaller model.

Experiment with different settings to find a balance between response quality, speed, and available memory.

## 5. Start the LM Studio API Server

Open WebUI needs an API endpoint to communicate with the model.

1. Navigate to the **Developer** tab in LM Studio.
2. Find the local server controls.
3. Enable **Start Server**.
4. Confirm that the server is running.

LM Studio normally uses port `1234` for its local API server.

The standard OpenAI-compatible API endpoint is:

`http://localhost:1234/v1`

Official documentation: [LM Studio Local API Server](https://lmstudio.ai/docs/developer/core/server)

## 6. Allow Open WebUI to Access LM Studio

In this project, LM Studio runs on a separate Windows computer from the Linux machine hosting Open WebUI.

Because of this, the API server must be accessible over the local network rather than only through localhost.

On the computer running LM Studio:

1. Open the **Developer** tab.
2. Open the server settings.
3. Enable **Serve on Local Network**.
4. Confirm that the server is still running.
5. Find the Windows computer's local IP address.

You can find the IP address in Windows using:

```powershell
ipconfig
```

Look for the IPv4 address under the network adapter being used.

For example, if the Windows computer has the address `192.168.12.100`, the API base URL would be:

`http://192.168.12.100:1234/v1`

Replace the example address with the actual IP address of the computer running LM Studio.

### Windows Firewall

If Open WebUI cannot connect to LM Studio, check Windows Firewall.

Allow inbound TCP traffic to the LM Studio API port (`1234`) from the Linux machine running Open WebUI. Restrict the rule to the trusted local network or the Open WebUI host where practical.

Do not expose the LM Studio API directly to the public internet. Enabling network access makes the server reachable beyond the local computer. Use authentication if enabled in your LM Studio server settings, and keep access restricted to trusted devices.

Official documentation: [Serve on Local Network](https://lmstudio.ai/docs/developer/core/server/serve-on-network)

## 7. Connect LM Studio to Open WebUI

Once the LM Studio server is running and accessible over the network, Open WebUI can use it as a model provider.

The Open WebUI connection is configured through its administrator settings:

1. Open Open WebUI in your browser.
2. Navigate to **Admin Settings**.
3. Open **Connections**.
4. Find the OpenAI-compatible connection settings.
5. Add a new connection if one does not already exist.
6. Enter the LM Studio API base URL:

   `http://WINDOWS_IP:1234/v1`

7. Replace `WINDOWS_IP` with the actual IP address of the Windows computer running LM Studio.
8. Enter an API key only if authentication is enabled on the LM Studio server.
9. Save the connection.
10. Refresh the model list and select the model being served by LM Studio.

The exact labels can vary between Open WebUI versions. The important part is that Open WebUI uses the network address of the LM Studio machine, not `localhost`, because the two applications are running on different computers.

See the separate [Open WebUI Setup](openwebui-setup.md) guide for the rest of the interface configuration.

## 8. Verify the Connection

After configuring the connection:

1. Make sure the model is loaded in LM Studio.
2. Make sure the LM Studio API server is running.
3. Open a new chat in Open WebUI.
4. Select the model provided by LM Studio.
5. Send a simple test prompt.

For example:

`Explain what a Wazuh SIEM does. Keep the answer concise.`

If the model responds, Open WebUI is successfully communicating with LM Studio.

You can then enable the Wazuh tool connection in Open WebUI and begin testing the AI-assisted SIEM workflow.

## Troubleshooting

| Problem | Possible resolution |
| --- | --- |
| Model does not fit in VRAM | Try a smaller model or a more heavily quantized version. |
| Model loads but responds slowly | Check GPU offload and whether processing is falling back to system RAM or CPU. |
| Context length is too small | Increase the context length and reload the model. |
| Open WebUI cannot connect | Confirm the server is running, network access is enabled, and the IP and port are correct. |
| Connection times out | Check Windows Firewall and local network connectivity. |
| Model does not appear in Open WebUI | Refresh the model list and confirm the LM Studio API endpoint is correct. |
| Wazuh tool calls fail or produce errors | Check the model's tool-calling support and available context length. |

## References

- [LM Studio Downloads](https://lmstudio.ai/download)
- [LM Studio Getting Started](https://lmstudio.ai/docs/app/basics)
- [LM Studio Model Loading](https://lmstudio.ai/docs/app/basics)
- [LM Studio Local API Server](https://lmstudio.ai/docs/developer/core/server)
- [LM Studio Network Access](https://lmstudio.ai/docs/developer/core/server/serve-on-network)
- [LM Studio CLI Documentation](https://lmstudio.ai/docs/cli)
