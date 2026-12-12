# Module 3, Demo 1: Step-by-Step Guide (Agent Interoperability with A2A)

**Goal:** two agents built with different frameworks are discovered and called through one protocol, A2A.

> ⚠️ **Before anything else:** `GROQ_API_KEY` in this demo's `.env` was **empty** on 11 Dec 2026. See [0.3](#03-add-your-key-to-env).

> Hitting Groq limits, or no Groq key? See [Bedrock fallback](#bedrock-fallback-if-groq-hits-a-token-limit).

Blocks marked **Tell participants** are your talking points.

> Verified on macOS with Python 3.12, `a2a-sdk` 1.4.1, `groq` 1.7.0, `langchain-groq` 1.2.1 and Groq `openai/gpt-oss-120b`.
> Tests used a temporary virtual environment and a Groq key passed in from the Module 1 demo. The Windows commands were not run.

---

## The big picture

```
                 1. GET agent card
 client.py ───────────────────────────>  Math Agent   :9001  (plain Groq SDK)
     │     ───────────────────────────>  Writer Agent :9002  (LangChain)
     │
     ├── 2. Groq model reads the cards and picks an agent
     │
     └── 3. A2A SendMessage (JSON-RPC over HTTP) ──> chosen agent
         <── 4. Task: state + artifact (the answer)
```

> **Tell participants**
> - **MCP** connects an agent to **tools**. **A2A (Agent2Agent)** connects an agent to **other agents**.
> - Without a shared protocol, every framework needs its own adapter for every other framework.
> - With A2A, each agent implements the protocol once, and publishes an **Agent Card** that says what it can do.
> - The caller does not know, or care, which framework is inside an agent.

| Module 1 and 2 (MCP) | This demo (A2A) |
|---|---|
| Client calls a **tool** | Client hands a **task** to an **agent** |
| Tools discovered with `tools/list` | Skills discovered from the Agent Card |
| Result of a function call | A task with a state and artifacts |
| stdio or streamable HTTP | HTTP with JSON-RPC (in this demo) |

---

## Before the session (trainer only)

### 0.1 Open a terminal in the demo folder

```bash
cd /Users/kirancp/vscode/edureka/Module3_Demo_v1.0/demo1-a2a-agents/demo1-a2a-agents
```

### 0.2 Create the environment

```bash
/opt/homebrew/bin/python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell: `python -m venv .venv` then `.\.venv\Scripts\Activate.ps1`.

Python **3.11 or newer** is needed. The LangChain packages do not support 3.10.

**Using `uv` instead (optional):** `pyproject.toml` and `uv.lock` hold the same dependencies as `requirements.txt`. Skip the commands above, and in every terminal replace `python` with `uv run python`:

```bash
uv run python math_agent.py
uv run python writer_agent.py
uv run python client.py "What is 15% of 240?"
```

For the Bedrock fallback, add `--extra bedrock`, for example `uv run --extra bedrock python math_agent_bedrock.py`. The first run creates `.venv` and installs everything. Tested on 11 Dec 2026: both agents started and the client discovered them. The model calls were tested with `pip` only.

### 0.3 Add your key to `.env`

```
GROQ_API_KEY=<your key>
GROQ_MODEL=openai/gpt-oss-120b
```

With an empty key the error does **not** mention the key. You see `Connection error`, and `client.py` ends in a long traceback.

⚠️ Do not open `.env` while screen sharing.

### 0.4 Prepare three terminals

| Terminal | Used for |
|---|---|
| 1 | Math Agent |
| 2 | Writer Agent |
| 3 | Client and `curl` |

In **each** one, go to the demo folder and run `source .venv/bin/activate`.

### 0.5 Dry run

Terminal 1:

```bash
python math_agent.py
```

Terminal 2:

```bash
python writer_agent.py
```

Terminal 3:

```bash
python client.py "What is 15% of 240?"
```

**Expected:** `Router chose: Math Agent` and an answer of **36**. Then stop both agents with `Ctrl+C`.

---

## Step 1: Two agents, two frameworks

Open `math_agent.py` and `writer_agent.py` side by side. Show only `invoke()` in each.

| | Math Agent | Writer Agent |
|---|---|---|
| Built with | Groq SDK directly | LangChain (`prompt \| llm`) |
| Job | Solve step by step | Summarise or rewrite, at most 3 sentences |
| Port | 9001 | 9002 |

> **Tell participants**
> - `invoke()` is the agent's private logic: text in, text out.
> - These two share nothing. In real life they could be written by different teams or companies.
> - How would a third program call both? That is the problem A2A solves.

---

## Step 2: The executor, the bridge to A2A

In `math_agent.py`, open `MathExecutor`.

| Code | What happens |
|---|---|
| `new_task_from_user_message` | A **task** is created for the incoming message |
| `TASK_STATE_WORKING` | The caller can be told work has started |
| `invoke(...)` | The only line that touches our logic |
| `add_artifact(...)` | The answer is attached to the task |
| `TASK_STATE_COMPLETED` | The task is finished |
| `except` → `TASK_STATE_FAILED` | A failure is reported as a failure |

> **Tell participants**
> - The executor is the adapter. Wrap any framework in it and it speaks A2A.
> - Compare the two executors: apart from names and messages, they are the same.
> - `cancel` is not supported here. A long-running agent should support it.

---

## Step 3: The Agent Card and the server

Show `AgentSkill`, `AgentCard` and `build_app()`.

> **Tell participants**
> - The **card** is the agent's public business card: name, address, protocol version and skills.
> - The skill **description**, **tags** and **examples** are what a caller uses to choose. Write them as carefully as tool docstrings.
> - `build_app()` adds two routes: the card, and the endpoint that receives tasks.
> - `InMemoryTaskStore` forgets every task when the agent stops. Production needs a real store.

---

## Step 4: Start the agents

Terminal 1:

```bash
python math_agent.py
```

Terminal 2:

```bash
python writer_agent.py
```

**Expected:** each prints its address, then `Uvicorn running on ...`. Leave both running.

> **Tell participants:** unlike the stdio servers in Module 1, these are independent web services. We start them ourselves, and any client that can reach them can call them. They listen on `127.0.0.1`, so only this machine can.

---

## Step 5: Discovery

### 5.1 Read a card

Terminal 3:

```bash
curl -s http://127.0.0.1:9001/.well-known/agent-card.json | python -m json.tool
```

Windows PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:9001/.well-known/agent-card.json | ConvertTo-Json -Depth 6
```

**Expected:** JSON with `name`, `supportedInterfaces`, `capabilities` and `skills`.

> **Tell participants**
> - `/.well-known/agent-card.json` is a **fixed, standard path**. A client only needs the base address.
> - Compare the JSON with the Python in Step 3.

### 5.2 Open the root address in a browser

`http://127.0.0.1:9001/`

**Expected:** `Method Not Allowed` (405).

> **Tell participants:** this is correct. The endpoint accepts only POST.

### 5.3 Discover both agents

```bash
python client.py discover
```

**Expected:** `Math Agent` and `Writer Agent`, each with its URL, skill and tags.

> **Tell participants:** the client learns the **skills** at run time. It does not discover the **addresses**: they are listed in `AGENT_URLS`. Larger systems need a registry for that.

---

## Step 6: Walk through the client

Open `client.py`.

| # | Code | What happens |
|---|---|---|
| 1 | `A2ACardResolver` in `discover()` | Fetches each card |
| 2 | `pick_agent()` | Sends names and skills to Groq, which replies with an index |
| 3 | `create_client(agent=card, ...)` | Builds a client from the card alone |
| 4 | `client.send_message(...)` | Sends the task |
| 5 | `TASK_STATE_FAILED` check | Prints `FAILED:` and the agent's error |

> **Tell participants**
> - The router is **our** code. A2A does not choose agents for you.
> - There is no Groq-specific or LangChain-specific code in `ask_agent()`.

---

## Step 7: Run the client

### 7.1 A maths question

```bash
python client.py "What is 15% of 240?"
```

**Expected:** `Router chose: Math Agent`, then steps ending in **36**.

### 7.2 A writing task

```bash
python client.py "Summarize: The A2A protocol lets agents built with different frameworks discover each other through Agent Cards and exchange tasks over a standard interface."
```

**Expected:** `Router chose: Writer Agent`, then a short summary.

### 7.3 Ask both

```bash
python client.py --all "Explain what an API is in one sentence."
```

**Expected:** one answer from each agent (wording varies).

> **Tell participants**
> - Watch terminals 1 and 2: you can see the `GET` for the card and the `POST` for the task.
> - Same message format to both agents, two different frameworks behind them.

In test runs the router chose as expected in 3 of 3 tries for each of these: `What is 15% of 240?`, `Solve 3x + 5 = 20`, a rewrite request, and a summary containing numbers.

---
### 7.4 Optional Math Agent executions
**Powerful Math Agent**

```bash
  Warm-up (equations)
     
  ┌─────────────────────────┬─────────────────┐
  │         Prompt          │     Answer      │
  ├─────────────────────────┼─────────────────┤
  │ Solve 3x + 5 = 20       │ x = 5           │
  ├─────────────────────────┼─────────────────┤
  │ Solve 2(x - 4) = 3x + 1 │ x = -9          │
  ├─────────────────────────┼─────────────────┤
  │ Solve |2x - 3| = 7      │ x = 5 or x = -2 │
  ├─────────────────────────┼─────────────────┤
  │ Solve 4x - 7 > 9        │ x > 4           │
  └─────────────────────────┴─────────────────┘

  Quadratics and factoring

  ┌────────────────────────────┬───────────────────┐
  │           Prompt           │      Answer       │
  ├────────────────────────────┼───────────────────┤
  │ Solve x^2 - 5x + 6 = 0     │ x = 2 or x = 3    │
  ├────────────────────────────┼───────────────────┤
  │ Solve 2x^2 + 3x - 2 = 0    │ x = 0.5 or x = -2 │
  ├────────────────────────────┼───────────────────┤
  │ Factor x^2 - 9             │ (x - 3)(x + 3)    │
  ├────────────────────────────┼───────────────────┤
  │ Simplify (x^2 - 4)/(x - 2) │ x + 2, with x ≠ 2 │
  └────────────────────────────┴───────────────────┘

  Systems and word problems

  ┌───────────────────────────────────┬───────────┐
  │              Prompt               │  Answer   │
  ├───────────────────────────────────┼───────────┤
  │ Solve the system: x + y = 10 and  │ x = 7, y  │
  │ x - y = 4                         │ = 3       │
  ├───────────────────────────────────┼───────────┤
  │ The sum of two consecutive        │ 20 and 21 │
  │ integers is 41. What are they?    │           │
  ├───────────────────────────────────┼───────────┤
  │ A rectangle's length is 3 more    │ width 5,  │
  │ than twice its width, and its     │ length 13 │
  │ perimeter is 36. Find both sides. │           │
  ├───────────────────────────────────┼───────────┤
  │ A train travels 60 km/h for 2.5   │           │
  │ hours, then 80 km/h for 1.5       │ 270 km    │
  │ hours. What is the total          │           │
  │ distance?                         │           │
  └───────────────────────────────────┴───────────┘

  Good for discussion
  - Solve 2x + 3 = 2x + 7 has no solution. Check
    whether the model says so or invents an x.
  - Solve x + 1 = x + 1 has infinitely many solutions.
  - Solve x^2 + 4 = 0 has no real solutions (x = ±2i
    in complex numbers). The answer depends on whether
    the model assumes real or complex numbers.

  For the routing demo (Module 3)
  - Every prompt above should print Router chose: Math
    Agent.
  - python client.py --all "Solve 3x + 5 = 20" sends
    the same problem to both agents. Compare the
    step-by-step Math Agent with the Writer Agent,
    which is told to answer in at most 3 sentences.
  - Mix in Rewrite more clearly: the solution of the 
    equation is found by moving terms to see the
    router switch to the Writer Agent.
```
    
## Step 8: Look inside the protocol

### 8.1 Call an agent with no client library

```bash
curl -s -X POST http://127.0.0.1:9001/ \
  -H 'Content-Type: application/json' -H 'A2A-Version: 1.0' \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{"message":{"messageId":"m1","role":"ROLE_USER","parts":[{"text":"What is 2+3?"}]}}}' \
  | python -m json.tool
```

**Expected:** `result.task` with `status.state` = `TASK_STATE_COMPLETED`, the answer under `artifacts`, and the conversation under `history`.

> **Tell participants**
> - A2A is plain HTTP and JSON. Any language can call this agent.
> - The task has an **id** and a **contextId**, so it can be referred to later.

### 8.2 Leave out the version header

Run the same command **without** `-H 'A2A-Version: 1.0'`.

**Expected:** error `-32009`, `A2A version '0.3' is not supported by this handler. Expected version '1.0'.`

> **Tell participants:** a request with no version is treated as the old 0.3. Versioning matters when the two sides are built by different people.

### 8.3 Watch the task states

```bash
curl -sN -X POST http://127.0.0.1:9001/ \
  -H 'Content-Type: application/json' -H 'A2A-Version: 1.0' \
  -d '{"jsonrpc":"2.0","id":2,"method":"SendStreamingMessage","params":{"message":{"messageId":"m2","role":"ROLE_USER","parts":[{"text":"What is 2+3?"}]}}}'
```

**Expected:** four `data:` events:

```
TASK_STATE_SUBMITTED  →  TASK_STATE_WORKING  →  artifactUpdate  →  TASK_STATE_COMPLETED
```

> **Tell participants**
> - This is the **task lifecycle** from the executor in Step 2.
> - Streaming here means status events. The answer itself still arrives in one piece, because `invoke()` returns it all at once.
> - `client.py` uses `streaming=False`, so it does not show these steps.

---

## Step 9: When things go wrong

### 9.1 A request no agent can handle

```bash
python client.py "Book me a flight to Delhi."
```

**Expected:** `Router chose: Writer Agent` (3 of 3 test runs). No flight is booked. One run answered `You would like to book a flight to Delhi.`

> **Tell participants**
> - The router must pick **someone**. There is no "none of these".
> - The task can end as `COMPLETED` without the user's need being met. Completed does not mean correct.
> - If the reply is not a number, `pick_agent()` silently uses the first agent.

### 9.2 An agent is down

Stop the Writer Agent (`Ctrl+C` in terminal 2), then:

```bash
python client.py "Summarize: cats sleep a lot."
```

**Expected:** `! could not reach http://127.0.0.1:9002`, then `Router chose: Math Agent`. In the test run the Math Agent replied that it can only help with mathematics.

> **Tell participants:** the client carried on with what was left. Decide whether your system should do that, or stop and report that the right agent is missing.

Start the Writer Agent again.

### 9.3 An agent fails

Stop the Math Agent in terminal 1, then start it with a model that does not exist:

```bash
GROQ_MODEL=no-such-model python math_agent.py
```

PowerShell: `$env:GROQ_MODEL="no-such-model"; python math_agent.py`

Terminal 3:

```bash
python client.py "What is 15% of 240?"
```

**Expected:** `Router chose: Math Agent`, then `FAILED: Math agent error: Error code: 404 ... model_not_found`.

> **Tell participants**
> - The agent did not crash. It returned a task in state `FAILED` with a reason.
> - Note the raw provider error reached the caller. For outside callers, log the detail and send a shorter message.

**Restore:** press `Ctrl+C`, then run `python math_agent.py`. In PowerShell, first run `Remove-Item Env:GROQ_MODEL`.

---

## Step 10 (optional): One slow task blocks the agent

Start a long task and, **while it runs**, time a card request in another terminal.

Terminal 3:

```bash
python client.py --all "Write a detailed proof that there are infinitely many primes, with five worked examples."
```

A fourth terminal, straight away:

```bash
curl -s -o /dev/null -w '%{time_total}s\n' http://127.0.0.1:9001/.well-known/agent-card.json
```

**Expected:** several seconds instead of a few milliseconds (4.3s in the test run). The timing depends on how fast you type and how long the model takes.

> **Tell participants:** `execute()` is `async`, but `invoke()` is not, so it holds up the whole agent. Even discovery has to wait.

Fix, in `math_agent.py`: add `import asyncio`, and change one line:

```python
answer = await asyncio.to_thread(invoke, get_message_text(context.message))
```

This was tested on a copy: the card then returned in milliseconds during the long task. Restart the agent after editing.

---

## Bedrock fallback (if Groq hits a token limit)

Use this when Groq returns `429` or `413`, or is unreachable. It switches **only the model provider**. The executors, Agent Cards, prompts, router code and A2A messages stay the same.

| | Groq (default) | Bedrock fallback |
|---|---|---|
| Math Agent | `math_agent.py` | `math_agent_bedrock.py` |
| Writer Agent | `writer_agent.py` | `writer_agent_bedrock.py` |
| Client | `client.py` | `client_bedrock.py` |
| Model | `openai/gpt-oss-120b` | `us.anthropic.claude-haiku-4-5-20251001-v1:0` |
| Credential | `GROQ_API_KEY` | AWS credentials |

`llm_bedrock.py` holds the Bedrock code used by all three.

### Set up before the session

```bash
cd /Users/kirancp/vscode/edureka/Module3_Demo_v1.0/demo1-a2a-agents/demo1-a2a-agents
source .venv/bin/activate
python -m pip install -r requirements_bedrock.txt
```

With `uv` you need no install step: add `--extra bedrock` to each `uv run` command (see Step 0.2).

Bedrock uses your default AWS credentials (environment variables, AWS profile or IAM role). No `.env` change and no Groq key are needed. Optional overrides:

```
BEDROCK_MODEL=us.anthropic.claude-haiku-4-5-20251001-v1:0
BEDROCK_REGION=us-east-1
BEDROCK_MAX_TOKENS=2048
```

> ⚠️ On 11 Dec 2026 the default AWS credentials on this Mac were still the **account root user**. Use an IAM user or role limited to Bedrock model calls (`bedrock:InvokeModel`) instead. Bedrock calls are billed to the AWS account.

### Run

Stop any Groq agents first, because both versions use the same ports.

Terminal 1:

```bash
python math_agent_bedrock.py
```

Terminal 2:

```bash
python writer_agent_bedrock.py
```

Terminal 3:

```bash
python client_bedrock.py "What is 15% of 240?"
```

Each one first prints `LLM provider : Amazon Bedrock (...)`. In Steps 5 to 10, add `_bedrock` to the script name. The `curl` commands do not change. To go back to Groq, run the original files.

### What is different on Bedrock

| Step | Difference |
|---|---|
| 5 | The card descriptions say Amazon Bedrock |
| 9.1 | The router **explains that neither agent can book flights** instead of replying with a number. `pick_agent()` finds no number and uses the first agent, so you see `Router chose: Math Agent`, which then says it cannot book flights |
| 9.2 | The Math Agent answered the summary request instead of declining it (one test run) |
| 9.3 | Use `BEDROCK_MODEL=no-such-model python math_agent_bedrock.py`. The error is `ValidationException ... The provided model identifier is invalid`. In PowerShell, set and later remove `$env:BEDROCK_MODEL` |

> **Tell participants (9.1):** the model said "none of these", and our code threw that away. The weak point is the router code, not the model.

### Mix the two providers

Run one agent on each, then ask both:

```bash
python math_agent.py             # terminal 1: Groq
python writer_agent_bedrock.py   # terminal 2: Bedrock
python client_bedrock.py --all "Explain what an API is in one sentence."   # terminal 3
```

> **Tell participants:** the model provider is each agent's private choice. The caller uses the same A2A message for both and does not need the agent's credentials.

### How the switch works

```python
import llm_bedrock
import math_agent

math_agent.Groq = llm_bedrock.BedrockAsGroq   # invoke() now calls Bedrock
```

The Math Agent and the router use the plain AWS SDK (`boto3`). The Writer Agent still uses LangChain, with `ChatBedrockConverse` in place of `ChatGroq`. So the demo keeps its two different frameworks.

### What was tested

Tested on 11 Dec 2026 with `boto3` 1.44.23 and `langchain-aws` 1.10.3, with no Groq key:

- Discovery, the Step 7 runs, both raw calls in Step 8, and Steps 9 and 10
- Routing: 5 of 5 as expected for each of `What is 15% of 240?`, `Solve 3x + 5 = 20`, a rewrite request and a summary containing numbers
- The mixed setup, with Groq for the Math Agent

One earlier batch sent the two maths questions to the Writer Agent (3 of 3 each). It did not happen again in later runs and the cause was not found, so check the `Router chose` line in your dry run.

| Problem | Fix |
|---|---|
| `No module named 'langchain_aws'` | Install `requirements_bedrock.txt` in the active `.venv` |
| `Unable to locate credentials` | Configure AWS credentials, or set `AWS_PROFILE` |
| `AccessDeniedException` | Give the identity permission for the model, and check model access in the Bedrock console |
| `ValidationException ... model identifier is invalid` | Check `BEDROCK_MODEL`, including one left in the shell |
| `ThrottlingException` | Wait and run again |

---

## Wrap-up

Stop both agents with `Ctrl+C`.

**Key points**
1. A2A is for agent to agent, MCP is for agent to tool.
2. The Agent Card makes capabilities discoverable.
3. The executor wraps any framework in the same protocol.
4. Work is a task with a state and artifacts.
5. Choosing the agent, and checking the result, is still your job.

**Questions to ask participants**
1. Anyone can write a card that says anything. How would you decide which agent to trust?
2. When would you make something an MCP tool, and when an A2A agent?
3. What should the router do when no agent fits?

**Next:** Module 4 looks at identity and trust between agents.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Connection error` from an agent or the router | Check `GROQ_API_KEY` is filled in, then restart the agents. If it is, check the network |
| `No agents found` | Start both agents and keep their terminals open |
| `could not reach http://127.0.0.1:9002` | The Writer Agent is not running |
| `address already in use` | An old agent is still running. Stop it with `Ctrl+C` |
| `model_not_found` | Set `GROQ_MODEL=openai/gpt-oss-20b` in `.env`, or unset a `GROQ_MODEL` left in the shell |
| `401` or invalid API key | Create a new key at https://console.groq.com/keys |
| `.env` change has no effect | Restart the agents. A variable already set in the shell wins over `.env` |
| `No module named 'a2a'` | Activate `.venv` in that terminal |
| `429` or `413` from Groq | Wait a minute, or use the [Bedrock fallback](#bedrock-fallback-if-groq-hits-a-token-limit) |

**Differences from `Readme.md`:** it is written for Windows, creates a new `demo3-a2a-agents` folder (not needed, use the existing one), and suggests copying `.env` from `..\demo1-minimal-mcp-server`, which is not next to this folder. It also has Bedrock fallback and `uv` sections, added on 11 Dec 2026, and now says Python 3.11 or newer.
