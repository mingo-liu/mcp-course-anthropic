# MCP Chat

MCP Chat is a command-line interface application that enables interactive chat capabilities with AI models through the Anthropic API (supporting both Anthropic Claude models and DeepSeek models via DeepSeek's Anthropic-compatible endpoint). The application supports document retrieval, command-based prompts, and extensible tool integrations via the MCP (Model Context Protocol) architecture.

## Prerequisites

- Python 3.10 to 3.13
- Anthropic API Key (for `main.py`) or DeepSeek API Key (for `main_deepseek.py`)

## Setup

### Step 1: Configure the environment variables

1. Create or edit the `.env` file in the project root (or export them in your shell environment) and set the variables for the provider you want to use:

For **Anthropic Claude** (`main.py`):

```env
CLAUDE_MODEL="claude-sonnet-4-0"
ANTHROPIC_API_KEY=""  # Enter your Anthropic API secret key
```

For **DeepSeek** (`main_deepseek.py`):

```env
DEEPSEEK_API_KEY=""  # Enter your DeepSeek API secret key
DEEPSEEK_MODEL="deepseek-flash"  # Optional: defaults to "deepseek-flash" (also supports "deepseek-v4-pro")
# DEEPSEEK_ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"  # Optional override
```

### Step 2: Install dependencies

#### Option 1: Setup with uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. Install uv, if not already installed:

```bash
pip install uv
```

2. Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
uv pip install -e .
```

4. Run the project

```bash
# Run with Anthropic Claude
uv run main.py

# Or run with DeepSeek
uv run main_deepseek.py
```

#### Option 2: Setup without uv

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies, and set `USE_UV=0` in the `.env` file:

```bash
pip install "anthropic<1" python-dotenv prompt-toolkit "mcp[cli]>=1.8.0,<2" "certifi==2026.10.18"
```

3. Run the project

```bash
# Run with Anthropic Claude
python main.py

# Or run with DeepSeek
python main_deepseek.py
```

## Usage

### Basic Interaction

Simply type your message and press Enter to chat with the model.

### Document Retrieval

Use the @ symbol followed by a document ID to include document content in your query:

```
> Tell me about @deposition.md
```

### Commands

Use the / prefix to execute commands defined in the MCP server:

```
> /format deposition.md
```

Commands will auto-complete when you press Tab.

## MCP Prompt

Using `> /format report.pdf` as an example, executing an MCP prompt involves **3 LLM calls** in a standard flow:

1. **Fetch Prompt Template (0 LLM calls)**: The client detects the `/` command and calls `get_prompt` on the MCP server. The returned `format` prompt only injects the document ID (`report.pdf`) without its contents, and instructs the model to edit the document via `edit_document` before returning the final version.
2. **1st LLM Call (Read Document)**: Since `edit_document` requires an exact match for `old_str`, the model first returns `tool_use` to call `read_doc_contents("report.pdf")`. The client fetches the original text from the MCP server and appends it to the conversation.
3. **2nd LLM Call (Persist Edit)**: The model rewrites the content into Markdown and returns `tool_use` to call `edit_document`, persisting the updated content back to `docs` on the MCP server (rather than merely printing it in the chat).
4. **3rd LLM Call (Final Response)**: After receiving the successful `tool_result`, the model outputs the final Markdown version of the document (`stop_reason == "end_turn"`), ending the loop.

## Development

### Adding New Documents

Edit the `mcp_server.py` file to add new documents to the `docs` dictionary.

### Implementing MCP Features

To fully implement the MCP features:

1. Complete the TODOs in `mcp_server.py`
2. Implement the missing functionality in `mcp_client.py`

### Linting and Typing Check

There are no lint or type checks implemented.
