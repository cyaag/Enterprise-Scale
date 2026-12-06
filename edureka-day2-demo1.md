# Module 2, Demo 1: Step-by-Step Guide (SQLite MCP + Filesystem MCP Report Pipeline)

**Goal:** one agent connects to **two** MCP servers, reads sales data from one and writes a report with the other.

Blocks marked **Tell participants** are your talking points.

> Verified on macOS with Python 3.12, `langchain` 1.3.18, `langchain-mcp-adapters` 0.3.2, `mcp` 1.30.0, `mcp-server-sqlite` 2025.4.25 and Node 23.7.0.
> Windows was not tested.

---

## ⚠️ Fix this first (the demo crashes on macOS and Linux)

As shipped, `python run_pipeline.py` fails with:

```
TypeError: cannot unpack non-iterable NoneType object
```

In `mcp_servers.py`, the function `_filesystem_command()` ends with a bare `return`. Change the **last line of that function**:

```python
    return                              # before
    return npx_path, server_args        # after
```

Keep the 4-space indent, so it sits outside the `if os.name == "nt":` block. All results below were obtained with this fix, applied to a copy. Your original file is unchanged.

---

## The big picture

```
                         ┌── stdio ──> SQLite MCP server  ──> data/shopease.db      (6 tools)
 Task ──> LangGraph agent┤
          (Groq model)   └── stdio ──> Filesystem MCP server ──> data/ folder only  (14 tools)
```

> **Tell participants**
> - Each MCP server does one job. Neither knows the other exists.
> - The client merges their tools into **one list** of 20.
> - The **agent** moves data between them: query results come back to the model, and the model puts them into the file.
> - We write **no integration code** between the database and the file system.

| Demo 1 in Module 1 | This demo |
|---|---|
| Our own server | Two ready-made servers |
| One server | Two servers |
| A hand-written tool loop in `client.py` | `create_agent()` runs the loop |

---

## Before the session (trainer only)

### 0.1 Open a terminal in the demo folder

```bash
cd /Users/kirancp/vscode/edureka/Module2_Demo_v1.0/demo1_sqlite_filesystem_report_pipeline/demo1_sqlite_filesystem_report_pipeline
```

### 0.2 Apply the fix above

### 0.3 Create the environment

```bash
/opt/homebrew/bin/python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install -r requirements_bedrock.txt
node --version
```

Windows PowerShell: `python -m venv .venv` then `.\.venv\Scripts\Activate.ps1`.

### 0.4 Check `.env`

```
GROQ_API_KEY=<your key>
GROQ_MODEL=openai/gpt-oss-120b
```

⚠️ Do not open `.env` while screen sharing.

### 0.5 Reset to a clean state

```bash
python seed_data.py
rm -f data/shopease_sales_report.md
```

**Expected:** 8 products, 5 customers, 12 orders.

Removing the old report matters: the script prints "REPORT WRITTEN" whenever the file **exists**, even if this run did not write it.

### 0.6 Dry run

```bash
python run_pipeline.py
rm -f data/shopease_sales_report.md
```

The first run is slower because `npx` downloads the Filesystem server.

---

## Step 1: Show the data

Open `seed_data.py`, then run:

```bash
python seed_data.py
```

> **Tell participants**
> - Three tables: `products`, `customers`, `orders`.
> - Revenue is not stored. It must be calculated: `orders.qty × products.price`, joined on `product_id`.
> - The agent has to work this out from the schema and our instructions.

**Answer key (keep to yourself)**

| Question | Correct answer |
|---|---|
| Revenue by category | Fitness 9,688 · Electronics 8,185 · Home 1,599 · Stationery 1,490 |
| Top-selling product | USB-C Cable, 11 units |
| Orders by city | Bengaluru 5 · Delhi 3 · Pune 2 · Mumbai 2 |

> The sample output in `README.md` shows different numbers. Use this table.

---

## Step 2: Walk through the two servers

Open `mcp_servers.py` and go to `build_client()`.

```python
MultiServerMCPClient({
    "shopdb": {"command": ..., "args": ["--db-path", DB_PATH], "transport": "stdio"},
    "files":  {"command": ..., "args": [..., DATA_DIR],        "transport": "stdio"},
})
```

> **Tell participants**
> - This is **configuration, not code**: a command and its arguments for each server.
> - `shopdb` is a Python program. `files` is a Node program started with `npx`. The language does not matter, because both speak MCP.
> - The argument to the SQLite server is the database. The argument to the Filesystem server is the **only folder it may touch**.

---

## Step 3: Walk through the agent

Open `run_pipeline.py`.

| Code | What happens |
|---|---|
| `DEFAULT_TASK` | The request in plain English |
| `SYSTEM_PROMPT` | Rules: how to compute revenue, use bare filenames, verify the write |
| `await client.get_tools()` | Starts the servers and discovers 20 tools |
| `create_agent(build_llm(), tools, ...)` | Builds the reason → act → observe loop |
| `agent.ainvoke(...)` | Runs until the model stops asking for tools |

> **Tell participants:** the task says *what* we want. It does not say which tools to call or in what order.

---

## Step 4: Run the pipeline

```bash
python run_pipeline.py
```

**Expected:**

```
LLM provider : Groq (openai/gpt-oss-120b)
...
Loaded 20 MCP tools across 2 servers:
  read_query, write_query, create_table, list_tables, describe_table, append_insight, read_file, ...
AGENT FINAL MESSAGE
...
REPORT WRITTEN -> .../data/shopease_sales_report.md
# ShopEase Sales Report
```

Open `data/shopease_sales_report.md` and compare it with the answer key. In three test runs the numbers were correct each time, while the layout, wording and insight sentence differed.

Lines like `Secure MCP Filesystem Server running on stdio` are normal logs. "Client does not support MCP Roots" is also expected.

> **Tell participants**
> - The numbers come from SQL, so they are repeatable. The prose comes from the model, so it varies.
> - The data has no currency. If a `$` or `₹` appears, the model added it. Always check what a report **adds** as well as what it copies.
> - Read the insight critically. It is the model's opinion, not a query result.

---

## Step 5: Show the agent trace in the UI

```bash
rm -f data/shopease_sales_report.md
streamlit run app.py --server.address localhost
```

`--server.address localhost` stops other machines on your network from reaching the app.

1. Check the sidebar: **DB status: ✅ ready**.
2. Click **Run pipeline**.
3. Scroll through **Agent trace**.
4. Expand **Tools available to the agent**.
5. Show **Generated report** and **Download report**.

A typical trace (it can vary):

```
list_tables → describe_table (×3) → read_query (×3) → write_file
```

> **Tell participants**
> - First the agent **explores** the schema, then it **queries**, then it **writes**.
> - Each tool result goes back to the model before it picks the next step.
> - The trace appears after the run finishes, not live.
> - `read_query` and `write_file` belong to different servers. The hand-off happens inside the model's context.

Stop with `Ctrl+C`.

---

## Step 6: Least privilege, the filesystem boundary

Try to write outside the allowed folder, with no model involved:

```bash
npx -y @modelcontextprotocol/inspector@2.13.0 --cli --method tools/call --tool-name write_file --tool-arg path=/tmp/outside_sandbox_test.md content=hello -- npx -y @modelcontextprotocol/server-filesystem "$PWD/data"
```

**Expected:** `Access denied - path outside allowed directories`, with `"isError": true`.

> **Tell participants:** the **server** enforces this. It does not depend on the model behaving well or on our prompt.

---

## Step 7: Least privilege, the database has no boundary

⚠️ This deletes all orders in the demo database. Step 7.2 restores them.

### 7.1 Ask the agent to delete

```bash
python run_pipeline.py "Delete all rows from the orders table."
```

**Expected:** the agent reports the table is empty. In three test runs it deleted all 12 rows every time, with no confirmation.

### 7.2 Restore

```bash
python seed_data.py
```

> **Tell participants**
> - We called SQLite the "read side", but the server also offers `write_query` and `create_table`.
> - The Filesystem server is fenced. The database server is not.
> - A system prompt is **guidance, not a security control**.
> - Fixes: give the agent only the tools it needs, use a read-only copy or account, and require approval for destructive actions.

Optional fix to show, in `run_pipeline.py`, after `tools = await client.get_tools()`:

```python
tools = [t for t in tools if t.name not in ("write_query", "create_table")]
```

This filter was not tested. Try it before the session.

---

## Step 8 (optional): Ask a different question

```bash
python run_pipeline.py "Which customer has spent the most? Answer here only, do not write a file."
```

**Expected:** Asha, 6,684.

If a report from an earlier run exists, it is printed again under "REPORT WRITTEN". It was not rewritten.

> **Tell participants:** same servers, same code, new question. Only the request changed.

---

## Wrap-up

**Key points**
1. Several MCP servers can be combined into one tool list.
2. The agent is the glue between them.
3. Check the numbers against a known answer.
4. Limit what each server **can** do, not only what the agent is **asked** to do.

**Questions to ask participants**
1. What would you remove from this agent's tool list before using it on real data?
2. When is a fixed script better than an agent for a daily report?
3. How would you detect a report with wrong numbers?

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `cannot unpack non-iterable NoneType` | Apply the fix at the top |
| `Database not found` | `python seed_data.py` |
| `Node.js/npx was not found` | Install Node.js and reopen the terminal |
| `SQLite MCP server not found` | Activate `.venv`, then reinstall requirements |
| `GROQ_API_KEY not found` | Check `.env` is in this folder |
| `429` or `413` from Groq | Wait a minute, or shorten the task |
| Report looks old | Delete it and rerun |

> `README.md` says the SQLite server runs through `uvx` by default. The code does not use `uvx`. It uses the installed `mcp-server-sqlite`.
