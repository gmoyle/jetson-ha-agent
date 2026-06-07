# Jetson HA Agent

A fully local AI agent stack for Home Assistant, designed to run on an NVIDIA Jetson device. No cloud. No API costs. Your home, controlled by a local LLM running on your own hardware.

## What This Is

A set of Docker services that wire together:

- **Ollama** (native, not Docker) — local LLM inference on the Jetson GPU
- **Open WebUI** — chat interface connected to local Ollama
- **agent-core** — FastAPI agentic loop using Ollama native tool calling
- **agent-tools** — FastAPI tool executor with Home Assistant REST bridge
- **ha-mcp** — FastMCP server exposing HA as native MCP tools for OpenClaw and other MCP clients

## Hardware Requirements

Tested on a Seeed reComputer Industrial J2012 (Jetson NX, 16GB):
- Xavier GPU, CUDA compute 7.2
- 14.5 GiB unified VRAM
- JetPack R35.5.0

Any Jetson with 8GB+ unified memory should work. The default model (gemma4:e4b) requires ~9.6GB.

## Prerequisites

- NVIDIA Jetson with JetPack installed
- Docker and Docker Compose
- Ollama installed natively (not in Docker — required for CUDA access)
- Home Assistant running and accessible
- A Home Assistant long-lived access token

## Setup

### 1. Install Ollama natively

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Configure Ollama to listen on all interfaces by editing the systemd override:

```bash
sudo systemctl edit ollama
```

Add:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_NUM_PARALLEL=4"
Environment="OLLAMA_NUM_THREAD=6"
Environment="OLLAMA_KEEP_ALIVE=10m"
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart ollama
```

### 2. Pull the model

```bash
ollama pull gemma4:e4b
```

For a faster, smaller coding-focused model:

```bash
ollama pull qwen2.5-coder:3b
```

### 3. Create your Home Assistant token

In Home Assistant: **Settings → People → [your user] → Long-Lived Access Tokens → Create Token**

Name it `jetson-agent` and copy the token.

### 4. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in your values:

```env
HA_URL=http://your-ha-ip:8123
HA_TOKEN=your_token_here
OLLAMA_BASE_URL=http://host.docker.internal:11434
```

### 5. Start the stack

```bash
docker compose up -d
```

## Services

| Service | Port | Description |
|---|---|---|
| Open WebUI | 3000 | Chat UI connected to local Ollama |
| agent-core | 8000 | Agentic loop with native tool calling |
| agent-tools | 9000 | Tool executor + HA REST bridge |
| ha-mcp | 9002 | FastMCP server for MCP clients |

## Using the Agent

### Via curl

```bash
curl -s -X POST http://localhost:8000/run \
  -H "Content-Type: application/json" \
  -d '{"goal": "Turn off all the lights in the house"}' | python3 -m json.tool
```

### Via Open WebUI

Open `http://your-jetson:3000` and select `gemma4:e4b` as the model.

### Via OpenClaw (MCP)

If you have OpenClaw installed:

```bash
openclaw mcp add ha-agent --url http://localhost:9002/mcp --transport streamable-http
openclaw mcp probe ha-agent
```

## MCP Tools (ha-mcp)

The ha-mcp service exposes 7 native MCP tools:

| Tool | Type | Description |
|---|---|---|
| `ha_get_entity_state` | Read | State + attributes of one entity |
| `ha_list_entities` | Read | All entities, filterable by domain |
| `ha_call_service` | Write | Control any device |
| `ha_list_automations` | Read | Automations with friendly names |
| `ha_render_template` | Read | Jinja2 template queries |
| `ha_get_config` | Read | HA version, location, components |
| `ha_get_logbook` | Read | Recent state history for an entity |

## Agent Tools (agent-tools REST API)

The agent-tools service exposes both Linux tools and HA tools as REST endpoints for agent-core:

- `POST /run` — safe shell command execution
- `GET /ha/states` — all entity states
- `GET /ha/state/{entity_id}` — single entity
- `POST /ha/service/{domain}/{service}` — call any service
- `GET /ha/automations` — list automations
- `POST /ha/template` — render Jinja2 template
- `GET /health` — health check including HA connectivity

## Architecture

```
OpenClaw ──MCP──► ha-mcp ──HTTP──► Home Assistant
                                         ▲
Open WebUI ──chat──► Ollama (local GPU)  │
                          ▲              │
agent-core ──tools──► agent-tools ───────┘
     │
     └──► Ollama (local GPU)
```

## Notes

- All inference runs locally on the Jetson GPU — no cloud API calls
- `host.docker.internal` is resolved via `extra_hosts: host-gateway` in compose
- Ollama must be installed natively (not in Docker) for CUDA support on Jetson
- The default model `gemma4:e4b` supports native tool calling and thinking mode

## License

MIT
