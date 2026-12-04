# Demo 2: Step-by-Step Guide (Debugging an MCP Server with MCP Inspector)

**Goal:** find four planted bugs in `buggy_server.py`, then confirm the fixes in `fixed_server.py`.

Blocks marked **Tell participants** are your talking points.

> Verified on macOS with Python 3.12, `mcp` 1.30.0, `groq` 1.7.0, Node 23.7.0 and MCP Inspector 2.13.0.
> The Windows commands were not run.

---

## The big picture

```
 MCP Inspector (you click)  ─┐
                             ├── JSON-RPC over stdin/stdout ──>  MCP server (Python)
 groq_client.py (LLM picks) ─┘
```

> **Tell participants**
> - An **MCP server** offers *tools* that a client can discover and call.
> - With the **stdio** transport, the client starts the server as a child process. Requests go in on **stdin**, replies come out on **stdout**. Logs belong on **stderr**.
> - The **Inspector** is a manual MCP client. It lets us test the server with no LLM involved, so we know whether a problem is in the server or in the model.

---

## Before the session (trainer only)

Do this before participants join.

### 0.1 Open a terminal in the demo folder

```bash
cd "/Users/kirancp/vscode/edureka/Module1_Demo-v1.0/Demonstration 2/demo2-debug-with-inspector"
```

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
node --version
```

### 0.4 Check `.env`

The file in this folder must contain:

```
GROQ_API_KEY=<your key>
GROQ_MODEL=openai/gpt-oss-120b
```

⚠️ Do not open `.env` while screen sharing.

### 0.5 Download the Inspector once

```bash
npx -y @modelcontextprotocol/inspector@2.13.0 --cli --method tools/list -- python -u fixed_server.py
```

You should see three tools: `add`, `divide`, `ask_groq`.

> **Why the version is pinned:** the steps below match the 2.13.0 screens. Newer releases ask for a newer Node than 23.7.

---

## Step 1: Show the buggy code

Open `buggy_server.py`. Note that the file gives the answers away: the top docstring lists all four bugs, and each is marked `# BUG n`. If you want participants to hunt for them, project a copy with those comments removed.

> **Tell participants**
> - `FastMCP("buggy-server")` creates the server.
> - `@mcp.tool()` publishes a Python function as a tool.
> - The function name, docstring and type hints become the **description and input schema** that a client (and an LLM) sees.
> - The code runs without crashing. All four bugs are quiet ones.

---

## Step 2: Bug 1, `print()` on stdout

Run:

```bash
python -c "import buggy_server"
```

**Expected:** `Server starting...`

Optional, to see it mixed into the protocol (macOS/Linux):

```bash
(echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"demo","version":"1"}}}'; sleep 3) | python -u buggy_server.py 2>/dev/null
```

**Expected:** a plain text line `Server starting...`, then the JSON reply.

> **Tell participants**
> - stdout is the **protocol channel**. Every line on it should be a JSON-RPC message.
> - Our `print()` put plain text on that channel.
> - The Inspector tolerates this and silently skips the line, so **you will not see it in the Inspector**. Other clients may report parse errors or fail.
> - `-u` turns off Python's output buffering. Without it, the stray line can sit in a buffer and the bug looks absent. This is why such bugs can seem to come and go.

---

## Step 3: Start the Inspector on the buggy server

```bash
npx -y @modelcontextprotocol/inspector@2.13.0 python -u buggy_server.py
```

1. If the browser does not open, copy the **full URL** from the terminal, including the token.
2. On the **python** server card, check it says **STDIO**.
3. Turn on the **toggle** next to *Disconnected*. It changes to **Connected**.
4. In the right panel, click **Protocol**.

A "Read-only session" banner is normal.

> **Tell participants**
> - The Inspector just started our server as a subprocess.
> - In **Protocol**, read from the bottom up (newest is first): `initialize` → `notifications/initialized` → `tools/list` and other list calls.
> - `initialize` is the handshake where client and server agree on a protocol version and capabilities.
> - The **Console** tab shows the server's **stderr** logs.

---

## Step 4: Bug 2, missing type hints and docstring

1. Click the **Tools** tab (the tools are already listed).
2. Click **add**.
3. Point out: **no description**, and `a` and `b` are **text boxes**.
4. Enter `a` = `2`, `b` = `3`. Click **Execute Tool**.

**Expected:** `23`

5. In **Protocol**, expand the `TOOLS/CALL add` entry (arrows icon). Show `"a": "2", "b": "3"`.
6. Click **divide** and compare: it has a description and **number** inputs.

> **Tell participants**
> - With no type hints, the SDK published `a` and `b` as **strings**.
> - `"2" + "3"` joins the text, giving `"23"`. No error is raised.
> - With no docstring, an LLM has only the name `add` to decide when and how to use it.
> - **Type hints and docstrings are part of your API**, not decoration.

Click the **X** beside *Results* to return to the inputs.

---

## Step 5: Bug 3, swallowed error

1. Click **divide**.
2. Enter `A` = `10`, `B` = `0`. Click **Execute Tool**.

**Expected:** `0`, with no error.

> **Tell participants**
> - The code catches `ZeroDivisionError` and returns `0`.
> - The caller cannot tell "the answer is 0" from "this failed".
> - An LLM would report this wrong value with confidence.
> - This is the most dangerous bug here because **everything looks successful**.

---

## Step 6: Bug 4, `.env` never loaded

1. Click **ask_groq**.
2. Enter `Say hi`. Click **Execute Tool**.

**Expected:** a red **Tool Error**: `Error executing tool ask_groq: 'GROQ_API_KEY'`

> **Tell participants**
> - The `.env` file exists and has a valid key, but nothing in this server **reads** it.
> - `os.environ["GROQ_API_KEY"]` raises `KeyError`, and the message is just the variable name.
> - The Inspector passes only a small set of environment variables to the server, so do not assume your shell variables reach it.
> - The server started fine. The failure appears only when this tool is **called**. Test every tool, not just the connection.

**Now stop the Inspector:** press `Ctrl+C` in the terminal.

---

## Step 7: Walk through the fixes

Open `fixed_server.py` beside `buggy_server.py`.

| Bug | Buggy | Fixed |
|---|---|---|
| 1 | `print("Server starting...")` | `logging` configured with `stream=sys.stderr` |
| 2 | `def add(a, b):` | `def add(a: float, b: float) -> float:` plus a docstring |
| 3 | `except ZeroDivisionError: return 0` | `raise ValueError("Cannot divide by zero")` |
| 4 | no `load_dotenv()` | `load_dotenv()` and a clear "key is not set" error |

> **Tell participants**
> - Log to stderr.
> - Describe your tools with types and docstrings.
> - Report failures as failures.
> - Load configuration explicitly, and say clearly what is missing.

---

## Step 8: Verify the fixes

```bash
npx -y @modelcontextprotocol/inspector@2.13.0 python -u fixed_server.py
```

Open the **new** URL (the token changes), turn on the toggle, then open **Console**.

**Expected:** `[server] INFO Server starting...`

Run the same tests in **Tools**:

| Test | Expected |
|---|---|
| `add` 2 and 3 | `5.0`, with a description and number inputs |
| `divide` 10 by 0 | Tool Error: `Cannot divide by zero` |
| `ask_groq` `Say hi` | A real greeting from Groq (wording varies) |

> **Tell participants**
> - The startup message still exists, but it now travels on stderr, so it is visible in **Console** and out of the protocol's way.
> - In **Protocol**, the failed `divide` call can still be marked **OK**. The *request* was delivered and answered. The failure is inside the result, as `"isError": true`.
> - That flag is how an LLM client learns the tool failed.

Press `Ctrl+C` when done.

---

## Step 9 (optional): Let the Groq model be the client

> **Tell participants**
> - Until now **we** chose the tool and arguments. Now the **model** chooses.
> - Flow: client lists tools → sends them with the question to Groq → model requests a tool → client calls the MCP server → result goes back to the model → model answers.
> - Lines starting `->` are tool calls. Lines starting `<-` are the server's replies.

### 9.1 The weak schema affects the model too

```bash
python groq_client.py buggy_server.py "Use the add tool to add 2 and 3"
python groq_client.py fixed_server.py "Use the add tool to add 2 and 3"
```

| Server | Tool call | Reply |
|---|---|---|
| Buggy | `add({'a': '2', 'b': '3'})` | `23` |
| Fixed | `add({'a': 2, 'b': 3})` | `5.0` |

> **Tell participants:** the model sent strings because the schema asked for strings. On the buggy server, read the final answer carefully. Sometimes the model repeats `23`, and sometimes it quietly says `5`, hiding the bug from the user. Always check the `<-` line, not only the final answer.

### 9.2 A real error reaches the model

```bash
python groq_client.py fixed_server.py "Use the divide tool to divide 10 by 0"
```

**Expected:** `<- ERROR: Error executing tool divide: Cannot divide by zero`, then the model explains it.

> **Tell participants:** because the server reported the failure honestly, the model can explain it instead of inventing a result.

### Things to know before running Step 9

- **The model may answer without calling a tool.** It often does for "What is 2 plus 3?" and for divide by zero on the buggy server. Run it again, or use it as a point: *the model decides*.
- **Do not use `groq_client.py` to show bug 4.** The client loads `.env` itself and passes its environment to the server, so `ask_groq` works even on the buggy server.

---

## Wrap-up

| Symptom | Likely cause | Where to look |
|---|---|---|
| Stray text or parse errors | `print()` to stdout | Run the server or import it in a terminal |
| Wrong argument types | Weak schema | Tools tab: inputs and description |
| Plausible but wrong output | Swallowed exception | Test edge cases: zero, empty, missing |
| `KeyError` for a variable | Environment not loaded | `.env` and `load_dotenv()` |
| Result looks odd | Any of the above | Protocol tab: raw request and response |

**Questions to ask participants**
1. Why is `print()` harmless in a normal script but risky in a stdio MCP server?
2. Which is worse for an agent, a crash or a wrong value returned as success? Why?
3. What would you test on your own MCP server before connecting an LLM to it?

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `No module named 'mcp'` | Activate `.venv` in this terminal before running `npx` |
| `No module named 'mcp.server.fastmcp'` | `python -m pip install "mcp[cli]>=1.2.0,<2"` |
| Browser says unauthorized | Open the full URL from the terminal, including the token |
| Port already in use | Stop the other Inspector with `Ctrl+C` |
| `GROQ_API_KEY is not set` (fixed server) | `.env` is missing, empty or not saved |
| `401` or invalid key | Create a new key at https://console.groq.com/keys |
