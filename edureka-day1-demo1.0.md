# Demo 1: Step-by-Step Guide (A Minimal MCP Server with Python SDK + Groq)

**Goal:** build an understanding of an MCP server (tools, a resource, a prompt), then let a Groq-hosted model decide which tools to call.

Blocks marked **Tell participants** are your talking points.

> Verified on macOS with Python 3.12, `mcp` 1.30.0, Node 23.7.0 and MCP Inspector 2.13.0.
> The Windows commands were not run.

---

## The big picture

```
 You ──question──> client.py ──question + tool list──> Groq model (openai/gpt-oss-120b)
                      │  ^                                   │
                      │  └──────── "call add(a, b)" ─────────┘
                      │
                      └── JSON-RPC over stdin/stdout ──> server.py (MCP server)
```

> **Tell participants**
> - **MCP (Model Context Protocol)** is a standard way to connect AI apps to tools and data.
> - The **server** offers capabilities. The **client** discovers and uses them. The **model** decides what to ask for.
> - The model never runs our code. It only *requests* a call. The client carries it out through the server.

| Capability | What it is | Who usually decides to use it | In this demo |
|---|---|---|---|
| **Tool** | A function that does something | The model | `add`, `current_time`, `word_count`, `summarize` |
| **Resource** | Read-only data with a URI | The application | `notes://{topic}` |
| **Prompt** | A reusable message template | The user | `explain` |

---

## Before the session (trainer only)

### 0.1 Open a terminal in the demo folder

```bash
cd "/Users/kirancp/vscode/edureka/Module1_Demo-v1.0/Demonstration 1/demo1-minimal-mcp-server"
```

Stay in this folder. `client.py` starts `server.py` by relative path.

### 0.2 Create the environment

macOS (the default `python3` on this machine is 3.8, which is too old):

```bash
/opt/homebrew/bin/python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 0.3 Check versions

```bash
python --version        # 3.10 or newer
python -m pip show mcp  # Version: 1.x, not 2.x
node --version          # needed for the Inspector
```

### 0.4 Check `.env`

```
GROQ_API_KEY=<your key>
GROQ_MODEL=openai/gpt-oss-120b
```

⚠️ Do not open `.env` while screen sharing.

### 0.5 Download the Inspector and do a dry run

```bash
npx -y @modelcontextprotocol/inspector@2.13.0 --cli --method tools/list -- python server.py
python client.py "How many words are in 'to be or not to be'?"
```

The first lists four tools. The second answers 6.

> The Inspector version is pinned because the steps below match its screens, and newer releases ask for a newer Node than 23.7.

---

## Step 1: Walk through the server

Open `server.py`.

### 1.1 Setup and logging

```python
load_dotenv()
logging.basicConfig(stream=sys.stderr, ...)
mcp = FastMCP("demo1-server")
```

> **Tell participants**
> - `load_dotenv()` reads the API key and model name from `.env`, so no secrets are in the code.
> - `FastMCP` handles the protocol for us. We only write Python functions.
> - Logs go to **stderr** because **stdout** carries the protocol messages. A stray `print()` would pollute it. (Demo 2 shows this.)

### 1.2 Tools

```python
@mcp.tool()
def add(a: float, b: float) -> float:
    """Add two numbers and return the sum."""
```

> **Tell participants**
> - The decorator publishes the function as a tool.
> - The **function name** becomes the tool name, the **docstring** its description, and the **type hints** its input schema.
> - This is all the model knows about the tool, so write them carefully.

Point at `summarize`:

> **Tell participants:** a tool can do anything Python can, including calling another LLM. Here one model calls a tool, and that tool calls Groq again.

### 1.3 Resource and prompt

```python
@mcp.resource("notes://{topic}")
@mcp.prompt()
```

> **Tell participants**
> - The resource is a **template**: `{topic}` is filled in by whoever reads it.
> - The prompt does **not** call a model. It only returns the text of a message.

### 1.4 Start

```python
mcp.run(transport="stdio")
```

> **Tell participants:** with stdio, the client launches the server as a child process and talks to it through stdin and stdout. There is no port or URL.

---

## Step 2: Check the server loads

```bash
python -c "import server; print(server.mcp.name)"
```

**Expected:** `demo1-server`

> **Tell participants:** this only checks that the file imports without errors. If you run `python server.py` directly it appears frozen. That is normal: it is waiting for a client.

---

## Step 3: Explore the server with MCP Inspector

```bash
npx @modelcontextprotocol/inspector@2.13.0 python server.py
```

1. If the browser does not open, copy the **full URL** from the terminal, including the token.
2. On the **python** server card, check it says **STDIO**.
3. Turn on the **toggle** next to *Disconnected*. It changes to **Connected**.
4. Click **Protocol** in the right panel.

A "Read-only session" banner is normal.

> **Tell participants**
> - The Inspector is a manual client, with **no AI involved**.
> - Read the messages from the bottom up: `initialize` (handshake), `notifications/initialized`, then the list calls such as `tools/list`.
> - This is **discovery**: the client learns what the server offers without any hard-coding.

### 3.1 Tools

1. Click the **Tools** tab. You should see **4** tools.
2. Click **add**. Show the description and the number inputs.
3. Enter `2` and `3`, then click **Execute Tool**. **Expected:** `5.0`
4. In **Protocol**, expand `TOOLS/CALL add` to show the request and response.
5. Click **summarize**, paste the text below, and execute.

```
MCP is an open standard that lets AI apps connect to external tools and data sources.
```

**Expected:** a short summary from Groq (wording varies).

> **Tell participants:** compare the form with the code. The inputs and descriptions came straight from the type hints and docstrings. `summarize` takes longer because the server is calling Groq.

### 3.2 Resource

1. Click the **Resources** tab.
2. Note **URIs (0)** and **Templates (1)**.
3. Open **Templates** and click **get_note**.
4. Enter `mcp` as the topic and click **Read Resource**.

**Expected:** `Note about mcp: MCP lets LLMs use tools and data in a standard way.`

> **Tell participants:** the list of fixed resources is empty because ours is a template. Filling in `topic` produces the URI `notes://mcp`.

### 3.3 Prompt

1. Click the **Prompts** tab, then **explain**.
2. Enter `MCP` as the concept and click **Get Prompt**.

**Expected:** a `user` message: `Explain 'MCP' to a beginner in 3 sentences.`

> **Tell participants:** we got a ready-made message, not an answer. A client app would send it to a model. Our `client.py` does not use resources or prompts, so the Inspector is where we see them.

**Stop the Inspector:** press `Ctrl+C` in the terminal.

---

## Step 4: Walk through the client

Open `client.py`.

| # | Code | What happens |
|---|---|---|
| 1 | `StdioServerParameters` + `stdio_client` | Starts `server.py` as a subprocess |
| 2 | `session.initialize()` | Handshake |
| 3 | `session.list_tools()` | Discovers the tools |
| 4 | the `tools = [...]` list | Converts MCP tool schemas to Groq's tool format |
| 5 | `groq.chat.completions.create(...)` | Sends the question and tools to the model |
| 6 | `session.call_tool(...)` | Runs the tool the model asked for |
| 7 | `messages.append({"role": "tool", ...})` | Returns the result to the model |
| 8 | `if not msg.tool_calls` | No more requests: print the final answer |

> **Tell participants**
> - Steps 5 to 7 run in a `while True` loop. This loop is the core of an **agent**.
> - `tool_choice="auto"` means the model may use a tool, several tools, or none.
> - Adding a tool to the server needs **no client change**, because the tools are discovered at run time.

---

## Step 5: Run the client

You do **not** start the server separately.

Lines starting `[server]` are the server's logs. Lines starting `->` are tool calls requested by the model.

### 5.1 Two tools in one question

```bash
python client.py "Use your tools: add 1234.5 and 6789, and get the current UTC time."
```

**Expected:**

```
Model: openai/gpt-oss-120b
Discovered tools: ['add', 'current_time', 'word_count', 'summarize']
-> calling MCP tool add({'a': 1234.5, 'b': 6789})
-> calling MCP tool current_time({})

Final answer: ... 8023.5 ... (current UTC time)
```

> **Tell participants:** the model chose the tools and filled in the arguments from plain English. It cannot know the current time by itself, so it needs the tool.

### 5.2 A single tool

```bash
python client.py "How many words are in 'to be or not to be'?"
```

**Expected:** `-> calling MCP tool word_count(...)`, answer **6**.

> **Tell participants:** we did not name the tool. The model matched the question to the tool's description.

### 5.3 A tool that calls an LLM

```bash
python client.py "Use the summarize tool on this: The Model Context Protocol is an open standard that lets AI apps connect to external tools and data sources through a uniform interface."
```

**Expected:** `-> calling MCP tool summarize(...)`, then a summary.

> **Tell participants:** there are two kinds of model call here. The client calls Groq to decide, and the `summarize` tool calls Groq to do the work.

### 5.4 The model decides (optional)

```bash
python client.py "What is 1234.5 + 6789, and what time is it in UTC?"
```

**Expected:** `current_time` is called. `add` is called only **sometimes** (2 of 6 test runs), because the model often does the sum itself.

> **Tell participants:** offering a tool does not force the model to use it. If a step must happen, say so clearly in the prompt or enforce it in your code. Never assume.

---

## Wrap-up

**Key points**
1. A server is ordinary Python functions with decorators.
2. Type hints and docstrings are what the model sees.
3. Clients discover capabilities at run time.
4. The model requests, the client executes, the server does the work.
5. Model behaviour can vary from run to run.

**Questions to ask participants**
1. What would happen if `add` had no docstring?
2. Should "send an email" be a tool, a resource or a prompt? What about "company leave policy"?
3. Why is it useful that the client does not hard-code the tool list?

**Next:** Demo 2 debugs a deliberately broken server with the Inspector.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `No module named 'mcp'` | Activate `.venv` in this terminal |
| `No module named 'mcp.server.fastmcp'` | `python -m pip install "mcp[cli]>=1.2.0,<2"` |
| `Connection closed` from the client | Run `python server.py` and read the error |
| `can't open file 'server.py'` | Run the client from the demo folder |
| `KeyError: 'GROQ_API_KEY'` | `.env` is missing or in the wrong folder |
| `401` or invalid API key | Create a new key at https://console.groq.com/keys |
| `model_not_found` | Set `GROQ_MODEL=openai/gpt-oss-20b` in `.env` |
| Browser says unauthorized | Open the full URL, including the token |
| Port already in use | Stop the other Inspector with `Ctrl+C` |
