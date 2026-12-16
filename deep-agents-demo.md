# Module 2, Demo 3: Step-by-Step Guide (A Basic Deep Agent on Amazon Bedrock)

**Goal:** show in about 10 minutes what makes an agent "deep": planning, a file system, custom tools and sub-agents, all from one `create_deep_agent(...)` call.

Blocks marked **Tell participants** are your talking points.

> Verified on macOS (Darwin 25.2) with Python 3.11.14, `deepagents` 0.7.46, `langchain-aws` 1.7.3 and Claude Haiku 4.5 on Bedrock (`us-east-1`). 6 test runs: 3 before the prompt change (no planning in any of them) and 3 after (planning in all 3).
> Not tested: the OpenAI version (the OpenAI account had no credits on 16 Dec 2026), LangSmith tracing (no valid key), the Sonnet model, Windows.

---

## The big picture

A plain agent is a loop: *model → call a tool → model → …*. A deep agent is the same loop with built-in extras for longer, multi-step work.

```
 user request
      │
      ▼
┌──────────────── Deep Agent (Claude Haiku 4.5 on Bedrock) ────────────────┐
│  write_todos ──► plan, then tick steps off                               │
│  get_weather ──► your custom tool                                        │
│  task        ──► "analyst" sub-agent (separate context)                  │
│  write_file  ──► /report.md  (virtual file, lives in agent state)        │
└──────────────────────────────────────────────────────────────────────────┘
      │
      ▼
 final answer + todos + files
```

| Capability | Built-in tool | Why it matters |
|---|---|---|
| Planning | `write_todos` (needs `TodoListMiddleware`) | The agent keeps a to-do list, so it stays on track |
| File system | `ls`, `read_file`, `write_file`, `edit_file` | Big content goes out of the prompt and results are saved |
| Sub-agents | `task` | A specialist works with its own clean context |
| Your tools | anything in `tools=[...]` | Connects the agent to your data and APIs |

**Compared with the earlier demos**

| | Module 2 Demo 1 / 2 | This demo |
|---|---|---|
| Agent builder | `create_agent` (LangGraph) | `create_deep_agent` (adds planning, files, sub-agents) |
| Tools from | MCP servers | A plain Python `@tool` function |
| Model | Groq, Bedrock as fallback | Bedrock (same `llm_bedrock.py` approach as Demo 1) |

---

## Before the session (trainer only)

### 0.1 Open a terminal

```bash
cd /Users/kirancp/vscode/edureka/Module2_Demo_v1.0/deepagents-demo/lca-deepagents/python
```

All commands below run from this folder. This project uses `uv` and its own `.venv` (Python 3.11), not the 3.12 venvs of the earlier demos.

### 0.2 Install the Bedrock extra

```bash
uv sync --extra bedrock
.venv/bin/python -c "import deepagents, langchain_aws; print('ok')"
```

**Expected:** `ok`. Without the extra you get `No module named 'langchain_aws'`.

### 0.3 AWS credentials

```bash
aws sts get-caller-identity
```

**Expected:** an identity is printed. The model needs permission for Bedrock `InvokeModel` and access to Claude Haiku 4.5 in `us-east-1`.

> ⚠️ On 16 Dec 2026 the default credentials on this Mac were the **account root user**. It works, but do not demo with root. Use an IAM user or profile: `export AWS_PROFILE=<your-profile>`.

Optional settings in `python/.env` (defaults shown):

```dotenv
BEDROCK_MODEL=us.anthropic.claude-haiku-4-5-20251001-v1:0
BEDROCK_REGION=us-east-1
BEDROCK_MAX_TOKENS=4096
```

### 0.4 Quiet the LangSmith errors

`.env` has `LANGSMITH_TRACING=true` but no `LANGSMITH_API_KEY`, so every run prints 401 errors from `api.smith.langchain.com`. They do not affect the agent, but they flood the screen. Set this in `.env`:

```dotenv
LANGSMITH_TRACING=false
```

### 0.5 Protect your secrets

`.env` holds an OpenAI key. Do not open it on a shared screen, and do not run `cat .env`.

### 0.6 Dry run

```bash
uv run python demo/basic_deep_agent_demo_bedrock.py
```

**Expected:** about 10 to 15 seconds, then four sections: Trace, Todos, Files, Final answer (Step 3). If the Todos section is empty, see Troubleshooting.

---

## Step 1: Walk through the code

Open `demo/basic_deep_agent_demo_bedrock.py`. It is about 80 lines.

### 1.1 The model

```python
import llm_bedrock
model = llm_bedrock.build_llm()
```

`demo/llm_bedrock.py` builds a `ChatBedrockConverse` with the default AWS credential chain. It is the same approach as Demo 1's `llm_bedrock.py`, so the agent code does not care which provider is behind it.

> **Tell participants:** "Swapping providers changes one line. The agent code stays the same."

### 1.2 A custom tool

```python
@tool
def get_weather(city: str) -> dict:
    """Get the current weather for a city (demo data: paris, mumbai, oslo)."""
```

> **Tell participants:** "A tool is a plain Python function. The model reads the **docstring** and the type hints to decide when and how to call it."

### 1.3 A sub-agent

```python
analyst = {
    "name": "analyst",
    "description": "Compares weather data and recommends the best city for an outdoor event.",
    "system_prompt": "You are a concise analyst. ...",
}
```

> **Tell participants:** "The sub-agent is just a name, a description and a prompt. The main agent decides when to delegate, using the description."

### 1.4 One call builds the deep agent

```python
agent = create_deep_agent(
    model=model,
    tools=[get_weather],
    subagents=[analyst],
    middleware=[TodoListMiddleware()],
    system_prompt=...,
)
```

| Argument | What it adds |
|---|---|
| `tools` | Your own tools, next to the built-in file tools |
| `subagents` | The `task` tool, which delegates to the `analyst` |
| `middleware=[TodoListMiddleware()]` | The `write_todos` planning tool (opt-in in `deepagents` 0.7.x) |
| `system_prompt` | Tells the agent to plan first (see Step 3) |

> **Tell participants:** "`create_deep_agent` returns a standard LangGraph agent. Streaming, checkpointing and human approval from Module 1 all work on it."

---

## Step 2: Run it

```bash
uv run python demo/basic_deep_agent_demo_bedrock.py
```

The task the agent receives:

> Get the weather for Paris, Mumbai and Oslo. Ask the analyst sub-agent which city is best for an outdoor picnic, then save a short report to /report.md.

**Expected:** a `Provider: Amazon Bedrock (...)` line, then the four sections below.

---

## Step 3: Read the output

### 3.1 Trace (the tool calls, in order)

```
-> write_todos({'todos': [... 'in_progress' ...]})      1. plans first
-> get_weather({'city': 'Paris'})                        2. your tool, three times
-> get_weather({'city': 'Mumbai'})
-> get_weather({'city': 'Oslo'})
-> write_todos({... 'completed' ...})                    3. ticks off step 1
-> task({'subagent_type': 'analyst', ...})               4. delegates
-> write_todos({...})
-> write_file({'file_path': '/report.md', ...})          5. saves the result
-> write_todos({...})                                    6. marks everything complete
```

This is the order seen in 3 of 3 runs with the current prompt. Exact wording varies.

> **Tell participants:** "The agent made its own plan and updated it as it worked. Nobody wrote these steps."

### 3.2 Todos

```
[completed] Get weather for Paris, Mumbai, and Oslo
[completed] Ask analyst sub-agent which city is best for outdoor picnic
[completed] Save report to /report.md
```

### 3.3 Files

`/report.md` is printed: a weather table and a recommendation (Mumbai in every run: 31°C and sunny, against 14°C cloudy and -2°C snowing).

> **Tell participants:** "This file is not on your disk. It lives in the agent's state, a virtual file system. A real backend can be configured to write to disk."

### 3.4 Final answer

A short summary that points to `/report.md`.

> **Tell participants:** "The sub-agent worked in its own context and returned only one summary. That keeps the main agent's context small."

---

## Step 4: Show why the prompt matters

This is the most useful teaching moment, because it really happened.

The first version of the system prompt said: *"Plan your work with todos and save final reports to files."* With Claude Haiku 4.5, the agent **never** called `write_todos` (0 of 3 runs): the Todos section was empty. The other tools worked fine.

The current prompt is stricter:

```
Your FIRST action on every request must be a write_todos call that lists your steps.
Update the todos as you finish each step and mark them all completed before you answer.
```

With it, planning appeared in 3 of 3 runs.

> **Tell participants:** "Planning is a tool the model chooses to use. A small model may skip it for an easy task. If you need it every time, say so in the system prompt, or use a stronger model."

(Optional) To compare, edit `system_prompt` in the script back to the one-line version, run twice, then restore it.

---

## Step 5 (optional): Try next

| Idea | What to expect |
|---|---|
| Ask a vague question, for example "Where should I go this weekend?" | The todo list changes: the agent plans around what it is missing |
| Add a second tool such as `get_flight_price` and change the task | The agent adds a step and calls it |
| Stream the steps live: `for chunk in agent.stream({...}, stream_mode="updates"): print(chunk)` | You see each step as it happens |
| Use a stronger model: `export BEDROCK_MODEL=<a Sonnet inference profile ID>` | Slower and costs more. Check that your account has access to it |

---

## OpenAI version (not available on 16 Dec 2026)

`demo/basic_deep_agent_demo.py` is the same demo with `openai:gpt-6-luna`. It stopped with `429 credit_balance_exhausted` because the OpenAI account has no credits. Use it only after adding credits at https://platform.openai.com/settings/organization/billing/. It was **not** run successfully, so its output is untested. Its system prompt is the original one-line version.

---

## Wrap-up

**Key points**
1. A deep agent is a normal agent plus planning, a file system and sub-agents.
2. Tools are plain Python functions. The docstring is what the model reads.
3. Sub-agents keep the main agent's context small.
4. Planning is chosen by the model. Prompt for it if you need it.
5. One function call builds it, and it is a standard LangGraph agent.

**Questions to ask participants**
1. When is a sub-agent worth the extra model call, and when is it not?
2. What could go wrong if the agent's files are only in memory?
3. How would you check that the agent really followed its plan?

**Next:** Module 3 (A2A agents).

---

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| Todos section is empty | The model skipped planning. Check the system prompt still has the "FIRST action" wording, or use a stronger model |
| `No module named 'langchain_aws'` | Run `uv sync --extra bedrock` |
| `Unable to locate credentials` | Configure AWS credentials, or set `AWS_PROFILE` |
| `AccessDeniedException` | Give the identity permission for the model, and check model access in the Bedrock console (region `us-east-1`) |
| `ThrottlingException` | Wait and run again (the client already retries 4 times) |
| `401 ... api.smith.langchain.com` | No valid LangSmith key. Set `LANGSMITH_TRACING=false` in `.env`. The agent is not affected |
| `429 credit_balance_exhausted` | You ran the OpenAI script, and the OpenAI account has no credits. Use the Bedrock script |
| `model_not_found` (OpenAI script) | The key cannot access that model. Use one it can |

**Differences from the shipped files:** the course repo defaults to Anthropic's API (`ANTHROPIC_API_KEY`) in `models.py`. This demo does not use that file. It loads `.env` itself with `override=True`, so `.env` values win over your shell variables.
