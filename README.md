# Project Kanai

Kanai (কানাই) is a Python AI companion that lets you start a conversation in your terminal and pick it up later. It stores chat history in SQLite and supports Gemini, OpenAI, and Ollama through a common provider interface.

The name and conversational style are inspired by Krishna’s friendship, patience, and guidance. Kanai is an AI companion.

## Terminal demo

```text
🦚 Kanai is awake!
Your personal AI companion is ready.

Choose an option:

1. Resume a conversation
2. Start a new conversation
3. Exit

Your choice: 2
Started a new conversation.
```

Send a message, type `exit`, and restart Kanai. Choose **Resume a conversation** and select the saved chat to continue with its history.

## Quick start

From a terminal with Git and Python installed:

```bash
git clone https://github.com/arnab-ghosh-dev/Kanai.git
cd Kanai
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Then install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Create a `.env` file in the repository root and choose one provider:

| Provider | Configuration |
| --- | --- |
| Gemini | Set `KANAI_LLM_PROVIDER=gemini` and `KANAI_GEMINI_API_KEY`. Use `KANAI_GEMINI_MODEL` to select a model available to your account. |
| OpenAI | Set `KANAI_LLM_PROVIDER=openai` and `KANAI_OPENAI_API_KEY`. Set `KANAI_OPENAI_MODEL` to a chat model available to your account. |
| Ollama | Set `KANAI_LLM_PROVIDER=ollama`. Start Ollama and pull the configured model. Use `KANAI_OLLAMA_MODEL` and `KANAI_OLLAMA_BASE_URL` to override the defaults of `mistral` and `http://localhost:11434`. |

For example, with Ollama running locally and `ollama pull mistral` completed:

```dotenv
KANAI_LLM_PROVIDER=ollama
KANAI_OLLAMA_MODEL=mistral
```

Run from the repository root:

```bash
python -m app.main
```

## Chat commands

| Command | Action |
| --- | --- |
| `new` | Start a new conversation. |
| `list` | List saved conversations and when they were last updated. |
| `resume` | Switch to a saved conversation. |
| `clear` | Clear the messages in the current conversation. |
| `delete` | Permanently delete the current conversation after confirmation. |
| `exit` or `quit` | Close Kanai. |

## How it works

- [CLI](app/main.py) handles conversation selection and chat commands.
- [Provider factory](app/llm/factory.py) selects the model adapter using your configuration.
- [Conversation memory](app/memory/conversation.py) stores and retrieves messages using [SQLite](app/memory/database.py).

Conversation history is stored in `data/kanai.db` on the machine running Kanai. To generate a response, Kanai sends the current conversation history to the selected provider. Choose Ollama with a local server to keep inference local. The repository ignores both the database and `.env`.

## Project status

The command-line app is implemented. A web interface is planned.
