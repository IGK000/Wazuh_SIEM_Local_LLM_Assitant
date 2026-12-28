# Open WebUI Setup – Local AI and Wazuh MCP Integration

This guide documents the installation and configuration of Open WebUI as the central interface for the Wazuh AI SIEM homelab.

Open WebUI provides the chat interface, connects to locally hosted language models through LM Studio, and allows the model to interact with Wazuh through the MCP server.


## 1. Installing Open WebUI with Docker

Open WebUI was deployed separately from the Wazuh MCP server using Docker.

Official repository:

https://github.com/open-webui/open-webui

Official installation documentation:

https://docs.openwebui.com/getting-started/quick-start/

### Download and install

Make sure Docker is installed and running on your Linux machine.

Generate a persistent secret key:

```bash
openssl rand -hex 32
```

Save the generated value somewhere secure. Do not publish it in your GitHub repository.

For a reproducible installation using the port mapping from this project, run:

```bash
docker run -d \
  --name open-webui \
  --restart always \
  -p 3000:8080 \
  -v open-webui:/app/backend/data \
  -e WEBUI_SECRET_KEY="YOUR_GENERATED_SECRET" \
  ghcr.io/open-webui/open-webui:main
```

This uses the official Open WebUI Docker image.

**Configuration explanation:**

| Parameter | Purpose |
|---|---|
| `-d` | Runs the container in the background |
| `--name open-webui` | Assigns the container name |
| `--restart always` | Automatically restarts the container |
| `-p 3000:8080` | Maps host port 3000 to container port 8080 |
| `-v open-webui:/app/backend/data` | Persists chats, users, and configuration |
| `WEBUI_SECRET_KEY` | Provides a persistent session-signing key |

The exact original installation command was not retained in the project notes; this is a reproducible equivalent using the confirmed container name and port mapping.

### Verify the container

```bash
docker ps
```

You should see Open WebUI running with a port mapping similar to:

```text
0.0.0.0:3000->8080/tcp
```

In my deployment, Open WebUI used host port 3000, while Uptime Kuma used port 3001 and the Wazuh MCP server used port 3002.

### Access Open WebUI

Open a browser and navigate to:

```text
http://LINUX_HOST_IP:3000
```

If accessing it locally:

```text
http://localhost:3000
```

The first startup may take a little time.

## 2. Initial account setup

When Open WebUI is first opened, it displays the account creation screen.

Create your administrator account.

The first account created automatically receives administrator privileges.

The administrator account provides access to:

- User management
- Admin settings
- Model provider connections
- MCP integrations
- Workspace configuration

Keep the administrator credentials secure.

Once the initial administrator account is created, public registration is disabled by default.

There is no need to create additional accounts for this single-user homelab deployment.

## 3. Connecting LM Studio as the model provider

LM Studio runs on a separate Windows machine and provides the local language model.

Open WebUI communicates with LM Studio through its OpenAI-compatible API.

### Configure the LM Studio server

Open LM Studio on your Windows machine.

1. Navigate to the Developer tab.
2. Start the local API server.
3. Confirm the server port (normally 1234).
4. Enable network access so other devices on your LAN can reach the server.

The default local API address is:

```text
http://localhost:1234
```

However, because Open WebUI runs on another machine, you must use the Windows machine's LAN IP address instead.

For example:

```text
http://192.168.x.x:1234/v1
```

The Windows firewall must also allow the Linux host to reach the LM Studio API.

### Add LM Studio to Open WebUI

Log in as the administrator.

Navigate to:

**Admin Settings → Connections**

Find the OpenAI-compatible connection option and click the `+` button.

Configure the connection:

| Setting | Value |
|---|---|
| Connection type | OpenAI-Compatible |
| Base URL | `http://WINDOWS_IP:1234/v1` |
| API Key | Your LM Studio API token, if authentication is enabled |

LM Studio does not require API authentication by default. If authentication is disabled, no real API key is required. If Open WebUI requires a value, follow its connection requirements and do not mistake a placeholder for an actual security credential.

Click Save.

Once connected, Open WebUI should be able to retrieve the models available through LM Studio.

Select your loaded local model from the model selector in a new chat.

**Note:** The exact Windows IP, model identifier, and original API-key field value used in our first connection were not preserved in the setup notes. Use the actual values displayed by your LM Studio installation.

Official LM Studio documentation:

https://lmstudio.ai/docs/developer/openai-compat

## 4. Connecting Open WebUI to the Wazuh MCP server

This is the most important part of the integration.

Open WebUI supports MCP connections over Streamable HTTP, allowing it to communicate with the Wazuh MCP server without installing an additional MCP proxy.

### Step 1: Connect Open WebUI to the Docker network

The MCP server runs in a separate Docker deployment.

Initially, Open WebUI was using Docker's default bridge network. I needed to connect it to the MCP server's Docker network.

My MCP network was:

```text
wazuh-main-server_default
```

Connect Open WebUI to that network:

```bash
docker network connect wazuh-main-server_default open-webui
```

Verify the connection:

```bash
docker network inspect wazuh-main-server_default
```

You should see both containers listed:

```text
open-webui
wazuh-main-server
```

Test connectivity from inside Open WebUI:

```bash
docker exec open-webui curl -s http://wazuh-main-server:3000/health
```

A successful response confirms that Open WebUI can reach the MCP container over the Docker network.

**Important:** We use the internal container port 3000, not the published host port 3002.

### Step 2: Generate the MCP bearer access token

The Wazuh MCP server uses bearer authentication.

During the MCP setup, we generated two separate authentication values:

- `AUTH_SECRET_KEY`
- `MCP_API_KEY`

The API key is exchanged for a bearer access token through the MCP server's authentication endpoint.

Navigate to your MCP server directory:

```bash
cd ~/Wazuh-MCP-Server
```

Run the command we used:

```bash
cd ~/Wazuh-MCP-Server; curl -s -X POST http://127.0.0.1:3002/auth/token -H 'Content-Type: application/json' -d "{\"api_key\": \"$(grep '^MCP_API_KEY=' .env | cut -d= -f2-)\"}"
```

This command:

1. Reads the `MCP_API_KEY` value from the `.env` file.
2. Sends it to the MCP server's `/auth/token` endpoint.
3. Receives the bearer access token in the response.

The response contains the generated access token.

Copy the returned token. You will need it when configuring the MCP connection in Open WebUI.

**Token expiration:** The MCP configuration uses:

```dotenv
TOKEN_LIFETIME_HOURS=168
```

168 hours equals seven days.

After the token expires, generate a new one using the same command and replace the old token in Open WebUI.
I used 168 hours in the .env file so I don't have to generate a new token everyday or every couple of hours.

The MCP API key and the returned bearer token are not interchangeable. Open WebUI needs the returned bearer access token.

### Step 3: Add the MCP server in Open WebUI

Log in using your administrator account.

Navigate to:

**Admin Settings → Integrations**

Under the Tools section, locate the external tool server/connector configuration and click the `+` button.

Choose:

```text
MCP (Streamable HTTP)
```

Configure the connection as follows:

| Field | Value |
|---|---|
| Connection type | MCP (Streamable HTTP) |
| Name | Wazuh |
| URL | `http://wazuh-main-server:3000/mcp` |
| Authentication | Bearer |
| Token / API Key | Paste the generated bearer access token |

The URL is the internal Docker address of the MCP server.

Do not use `127.0.0.1:3002` here. That address refers to the Open WebUI container itself when used from inside Docker.

Click Save.

If your Open WebUI version offers a Verify Connection button(looks like a restart button), use it to check connection before saving.

### Step 4: Enable Wazuh tools in a chat

Once the MCP connection is saved, open a new chat.

1. Select your LM Studio model.
2. Open the Tools menu (wrench icon).
3. Locate the Wazuh connection.
4. Enable it for the conversation.

The model can now use the tools exposed by the Wazuh MCP server.


## 5. Testing the AI SIEM integration

After configuring both LM Studio and the Wazuh MCP connection, test the integration with a simple request.

Example prompt:

```text
List all Wazuh agents and show their current status.
```

The expected workflow:

1. Open WebUI receives the prompt.
2. The prompt is sent to the selected LM Studio model.
3. The model determines that Wazuh data is required.
4. The model invokes the appropriate MCP tool.
5. The MCP server queries the Wazuh installation.
6. The results are returned to the model.
7. Open WebUI displays the response.

Try additional prompts:

```text
Show me the latest critical Wazuh alerts.
```

```text
Show the current status of my Windows agent.
```

```text
Summarize the most recent security events.
```

The exact results depend on the agents, alerts, and data available in your Wazuh installation.

## 6. Troubleshooting

| Problem | Possible resolution |
|---|---|
| Open WebUI cannot reach MCP | Check Docker network membership |
| MCP hostname cannot resolve | Verify both containers share `wazuh-main-server_default` |
| MCP authentication fails | Generate a new bearer token |
| MCP connection fails after seven days | Token may have expired |
| No models appear | Verify LM Studio server is running and the API URL is correct |
| LM Studio connection times out | Check Windows firewall and LAN accessibility |
| Model cannot invoke tools | Verify Wazuh is enabled in the chat Tools menu |
| MCP tools consume too much context | Reduce enabled toolsets or use a model with a larger context window |

Useful Docker commands:

```bash
docker ps
docker logs -f open-webui
docker logs -f wazuh-main-server
docker network inspect wazuh-main-server_default
```


---

## 7. Acknowledgments and documentation

This project uses several open-source projects:

- [Open WebUI](https://github.com/open-webui/open-webui)
- [Wazuh MCP Server – GenSec AI](https://github.com/gensecaihq/Wazuh-MCP-Server)
- [Wazuh](https://github.com/wazuh/wazuh)
- [LM Studio](https://lmstudio.ai/)

Official documentation:

- [Open WebUI Installation](https://docs.openwebui.com/getting-started/quick-start/)
- [Open WebUI MCP Integration](https://docs.openwebui.com/features/tools/mcp/)
- [LM Studio OpenAI-Compatible API](https://lmstudio.ai/docs/developer/openai-compat)
- [LM Studio Network Server Settings](https://lmstudio.ai/docs/developer/core/server/settings)
