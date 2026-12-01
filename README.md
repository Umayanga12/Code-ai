# Code-ai

Code-ai is a Python project for gathering software requirements through a conversational LangGraph workflow. It uses an AI agent to ask for missing information, maintain conversation state, and produce a structured requirements result.

## Features

- Conversational requirements gathering
- Missing-information prompts and human-in-the-loop interruptions
- Structured requirement responses
- LangGraph subgraph orchestration
- LangGraph CLI/server configuration
- Support for FastAPI and LangChain-based Python applications

## Tech Stack

- Python 3.13+
- LangGraph
- LangChain
- Pydantic
- FastAPI
- Uvicorn
- MongoDB support through PyMongo
- OpenAI, Google Generative AI, and Ollama integrations

## Project Structure

```text
.
├── agent/
│   ├── requirment_agent.py        # Requirements AI agent
│   ├── requirment_graph.py        # Requirements conversation graph
│   └── requirment_system_graph.py # Parent system graph
├── config/
├── core/
├── prompt/
├── responce_model/
├── tools/
├── graph.py                       # LangGraph entry point
├── langgraph.json                 # LangGraph server configuration
├── pyproject.toml                 # Project and dependency configuration
└── uv.lock                        # Locked dependencies
```

## Requirements

- Python 3.13 or newer
- `uv` for dependency and environment management
- API credentials for the configured LLM provider

## Installation

Clone the repository:

```bash
git clone https://github.com/Umayanga12/Code-ai.git
cd Code-ai
```

Create the environment and install dependencies:

```bash
uv sync
```

## Environment Variables

Create a `.env` file in the project root and configure the environment variables required by the LLM and database integrations. The project uses `dotenv` for environment loading.

Example:

```dotenv
# Add variables required by your selected provider and services
OPENAI_API_KEY=your_api_key
GOOGLE_API_KEY=your_api_key
MONGODB_URI=your_mongodb_connection_string
```

The required variable names may depend on the implementation in `core/` and the provider selected for `llm`.

## Running with LangGraph

The LangGraph entry point is defined in `graph.py` and configured in `langgraph.json`:

```json
{
  "graphs": {
    "default": "graph:create_graph"
  }
}
```

Start or develop with the LangGraph CLI if you have it installed:

```bash
langgraph dev
```

Alternatively, start the compiled graph from Python:

```python
from graph import create_graph

graph = create_graph()
```

## How It Works

1. The parent system state receives a message describing a software system.
2. The requirements subgraph invokes the requirements agent.
3. If information is missing, the graph raises an interruption and asks the user a question.
4. The user's response is added to the conversation and the agent continues.
5. Once complete, the structured requirements are stored in the system state.

## Development

Run Python using the project environment:

```bash
uv run python
```

Install a new dependency:

```bash
uv add package-name
```

Update locked dependencies:

```bash
uv lock
```

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Add or update tests where appropriate.
5. Open a pull request.

## License

No license file is currently included. Add a license if you intend to make the project's usage terms explicit.
