# Hotel Assistant with LangGraph

A conversational hotel travel assistant built with **LangChain** and **LangGraph**. It uses a ReAct-style agent loop to search hotels, check weather, estimate costs, book rooms, browse the web, and handle time/timezone queries via MCP.

Based on the DataCamp course *Agentic Systems with LangGraph*.

## Features

- **Hotel search** — find hotels by city and dates via a remote booking API
- **Cost calculation** — estimate stay totals including tax
- **Weather** — forecast for a city (Open-Meteo, no API key)
- **Room booking** — create reservations (use `hotel_id=1` for testing)
- **Web search** — Claude built-in web search for venues and attractions
- **MCP time tools** — current time, timezones, and date calculations

## Architecture

The agent follows a classic ReAct cycle:

```
START → reason → (tool calls?) → act → reason → … → END
```

| Component | Role |
|-----------|------|
| `reason` | LLM decides next step and may call tools |
| `act` | Executes custom Python tools via LangGraph `ToolNode` |
| `tools_condition` | Routes to tools when needed, otherwise ends |

**LLM:** Claude Sonnet (`claude-sonnet-4-5-20250929`) with Anthropic MCP client support.

**Tools:**

| Tool | Type | Description |
|------|------|-------------|
| `query_hotels` | Custom | Search available hotels |
| `calculate_total_cost` | Custom | Subtotal + tax |
| `get_weather` | Custom | Weather for a city/date |
| `book_room` | Custom | Complete a booking |
| Claude web search | Provider | Built-in web search (max 3 uses) |
| `time-mcp` | MCP | Timezone / current time / date help |

## Project structure

```
.
├── main.py          # CLI entrypoint with a sample Japan wellness query
├── assistant.py     # LangGraph agent (state, nodes, graph, LLM + MCP)
├── tools.py         # Custom tools + Claude web-search config
├── utils.py         # Console pretty-printing for messages
├── prompt.md        # System prompt for the hotel assistant
├── requirements.txt # Python dependencies
└── .env             # API keys (not committed)
```

## Prerequisites

- Python 3.10+
- An [Anthropic API key](https://console.anthropic.com/)

## Setup

1. **Clone the repo**

```bash
git clone <your-repo-url>
cd "Agentic Systems with Langgraph"
```

2. **Create and activate a virtual environment**

```bash
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# macOS / Linux
python -m venv .venv
source .venv/bin/activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
pip install langchain-anthropic
```

> `langchain-anthropic` is needed because the agent uses Claude. `langchain-deepseek` is listed in `requirements.txt` but unused by the current code.

4. **Configure environment variables**

Create a `.env` file in the project root:

```env
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

## Usage

Run the demo query (Japan onsen + weather + nearby hotel):

```bash
python main.py
```

The agent streams reasoning and tool results to the console as it runs.

Optionally visualize the LangGraph Mermaid diagram:

```bash
python assistant.py
```

## Example query

The default prompt in `main.py`:

> I'm looking for a relaxing wellness retreat in Japan. Where are the best natural hot springs (onsen) located, and what is the weather like there now? Find me a good hotel close by.

You can change that `HumanMessage` in `main.py` to try other travel requests.

## External services

| Service | Purpose | Auth |
|---------|---------|------|
| Anthropic Claude | LLM + web search + MCP client | `ANTHROPIC_API_KEY` |
| Hotel booking API | Search / availability / reservations | Public demo endpoint |
| Open-Meteo | Weather forecasts | None |
| Time MCP server | Timezone and date tools | Remote MCP URL |

## Notes

- For booking tests, use `hotel_id=1` as described in `prompt.md`.
- Custom tools run inside LangGraph’s `act` node; Claude web search and MCP tools are handled on the model/provider side.
- Do not commit `.env` or virtualenv folders.

## License

Add a license of your choice (e.g. MIT) if you plan to share this publicly.
