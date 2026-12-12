# Module 4, Demo 1: Step-by-Step Guide (An ACP Agent behind an ANP-style Trust Gateway)

**Goal:** build an agent with IBM BeeAI's ACP, then put a gateway in front of it that decides who may call it, using identities, signatures and a trust policy.

Blocks marked **Tell participants** are your talking points.

> Verified on macOS with Python 3.12, `acp-sdk` 1.0.3, `fastapi` 0.116.1, `uvicorn` 0.34.3, `cryptography` 51.0.1 and Groq `openai/gpt-oss-120b`.
> Tests ran in a copy of the demo, with a temporary environment and a Groq key passed in from the Module 1 demo. The Windows commands were not run.

---

## Note: startup fix (applied to your copy on 12 Dec 2026)

A fresh install crashed `acp_agent.py` with `ImportError: cannot import name 'LoggingHandler' from 'opentelemetry.sdk._logs'`. `acp-sdk` does not limit the version of OpenTelemetry, and version 1.46 removed that name. `requirements.txt` now contains this extra line (1.45.3 was installed in the test):

```
opentelemetry-sdk<1.46
```

Your copy already has it. Apply it to any other copy, such as one shared with participants.

---

## The big picture

```
 client.py ──signed request──> gateway.py :8000 ──ACP POST /runs──> acp_agent.py :8001 ──> Groq
 (DID + signature)              │
                                ├─ 1. resolve the DID, verify the signature
                                ├─ 2. replay check
                                ├─ 3. trust policy (level, skill, input size)
                                └─ 4. audit log
```

> **Tell participants**
> - **ACP** (Agent Communication Protocol, from IBM BeeAI) is a REST-first way for agents to talk. It answers **how** to call an agent.
> - ACP on its own answers **anyone** who can reach it. It does not ask who is calling.
> - **ANP** (Agent Network Protocol) is about identity and trust between agents on an open network, using **DIDs**. It answers **who** is calling.
> - Our **gateway** speaks ANP-style requests on the front and ACP on the back. That is a multi-protocol gateway.

| Module 3 (A2A) | This demo |
|---|---|
| Discovery through an Agent Card | Discovery through `GET /agents` |
| The caller is anonymous | The caller **proves who it is** |
| Anyone can call an agent | A **policy** decides what each caller may do |
| No record of calls | Every decision goes in an **audit log** |

> ⚠️ **Read this first.** ACP **merged into A2A** in August 2025 and its repository was archived. `acp-sdk` still runs, so it is a good way to learn a REST-first protocol, but new production systems should use A2A.
> The trust part is a **teaching model**. Real ANP hosts each agent's DID document on its own domain and adds encryption. Here the `registry/` folder stands in for those domains, and nothing is encrypted.

---

## Before the session (trainer only)

### 0.1 Open a terminal in the demo folder

```bash
cd /Users/kirancp/vscode/edureka/Module4-Demo_v1.0/demo1-acp-anp-trust
```

### 0.2 Create the environment

```bash
/opt/homebrew/bin/python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip show acp-sdk
```

`pip show` should report `Version: 1.0.3`. Python **3.11 or newer** is needed, because of `acp-sdk`.

Windows PowerShell: `python -m venv .venv` then `.\.venv\Scripts\Activate.ps1`.

### 0.3 Add your key to `.env`

```
GROQ_API_KEY=<your key>
GROQ_MODEL=openai/gpt-oss-120b
```

On 12 Dec 2026 `GROQ_API_KEY` in this demo's `.env` was **empty**. The failure does not mention the key: the agent reports `Connection error` and the gateway answers `502 acp_error`.

⚠️ Do not open `.env` while screen sharing. The `keys/` folder holds the demo **private keys**, so keep it off screen too.

### 0.4 Create the identities and clear the log

```bash
python identity.py
rm -f audit.log.jsonl
```

**Expected:** four lines, `alice`, `bob`, `dave` marked `[published]` and `mallory` marked `[NOT published]`.

Running it again replaces every key and every DID document. That is safe, as long as you do it before the gateway handles requests.

### 0.5 Prepare three terminals

| Terminal | Used for |
|---|---|
| 1 | ACP agent |
| 2 | Gateway |
| 3 | Client and `curl` |

In **each** one, go to the demo folder and run `source .venv/bin/activate`.

### 0.6 Dry run

Terminal 1: `python acp_agent.py`. Terminal 2: `python gateway.py`. Terminal 3:

```bash
python client.py scenarios
```

**Expected:** the last line says `10/10 scenarios behaved as the trust model expects`. Then stop both servers with `Ctrl+C` and run `rm -f audit.log.jsonl`.

---

## Step 1: The ACP agent

Open `acp_agent.py`.

| Code | What happens |
|---|---|
| `Server()` | The ACP server |
| `@server.agent(name=..., description=...)` | Publishes a function as an agent |
| `input: list[Message]` | The incoming messages |
| `yield MessagePart(...)` | The reply |
| `ask_llm(...)` | One call to Groq: the agent's whole logic |

There are two agents: `qa_agent` (answers in at most 3 sentences) and `summary_agent` (summarises in two).

> **Tell participants**
> - An agent is an `async` generator that yields its answer.
> - `ask_llm` is a blocking call, so it runs with `asyncio.to_thread`. Without that, one slow answer would hold up the whole server. (Module 3, Step 10 showed this problem.)
> - Nothing in this file checks who is calling.

---

## Step 2: Start the ACP agent and discover it

Terminal 1:

```bash
python acp_agent.py
```

**Expected:** `ACP server on http://127.0.0.1:8001  (agents: qa_agent, summary_agent)`.

Terminal 3:

```bash
python client.py agents
```

**Expected:**

```
- qa_agent: Answers short questions about AI agents and protocols.
- summary_agent: Summarizes text in two sentences.
```

Now the same thing without any library:

```bash
curl -s http://127.0.0.1:8001/agents | python -m json.tool | head -20
```

And a run:

```bash
curl -s -X POST http://127.0.0.1:8001/runs -H 'Content-Type: application/json' \
  -d '{"agent_name":"qa_agent","mode":"sync","input":[{"parts":[{"content":"What is 2+2?","content_type":"text/plain"}]}]}' \
  | python -m json.tool | grep -E '"(status|agent_name|content)"'
```

**Expected:** `"agent_name": "qa_agent"`, `"status": "completed"` and the answer.

> **Tell participants**
> - ACP is plain REST: `GET /agents` to discover, `POST /runs` to run.
> - Compare with A2A: ACP has no Agent Card and no JSON-RPC. The agent list **is** the discovery.
> - The `metadata` fields are mostly `null`. Our agents describe themselves with only a name and a description.

---

## Step 3: No protection

```bash
python client.py direct "What is the Agent Communication Protocol (ACP) for AI agents, in one sentence?"
```

**Expected:** `ACP replied with NO identity check and NO policy:` and an answer (wording varies).

> **Tell participants**
> - Anyone who can reach port 8001 can use this agent, with any text, as often as they like.
> - It also costs us Groq tokens each time.
> - The agent is not wrong to behave this way. Authentication belongs in front of it. That is the gateway's job.
> - **Use the full name** "Agent Communication Protocol" in prompts. A bare "ACP" may be answered as another organisation with the same letters.

---

## Step 4: Identity

### 4.1 Show a DID document

```bash
cat registry/alice.json
```

> **Tell participants**
> - `did:wba:org-a.example:agents:alice` reads as: method `wba`, domain `org-a.example`, agent `alice`.
> - The document holds alice's **public key**. Anyone may read it. It is how a stranger checks alice's signatures.
> - In real ANP this file is fetched from `org-a.example` over HTTPS. Whoever controls the domain controls the document. Here, the `registry/` folder plays that role.

### 4.2 Show the private keys exist, but do not open them

```bash
ls keys
```

> **Tell participants:** each agent keeps its **private key** and never shares it. `.gitignore` keeps `keys/` out of git. A stolen private key means a stolen identity.

### 4.3 Walk through `identity.py`

| Function | What happens |
|---|---|
| `setup()` | Creates an Ed25519 key pair per agent and publishes the public half. `mallory` is **not** published |
| `sign_request()` | Builds the request (DID, skill, text, timestamp, nonce) and signs it |
| `canonical()` | Writes the JSON in one fixed form, so signer and checker sign the same bytes |
| `verify_envelope()` | Resolves the DID, checks the time, checks the signature |

> **Tell participants**
> - The **timestamp** shows the request is fresh. The **nonce** is a one-time number, so a copied request can be spotted.
> - The signature covers **every field**. Changing one letter breaks it.

---

## Step 5: The trust policy and the gateway

### 5.1 The policy

```bash
cat trust_policy.json
```

| Level | Allowed skills | Max input |
|---|---|---|
| internal | ask, summarize | 2000 characters |
| partner | ask | 500 characters |

| Agent | Domain | Trust |
|---|---|---|
| alice | org-a.example | internal (explicit entry) |
| bob | org-b.example | partner (explicit entry) |
| dave | org-b.example | partner (inherited from the domain) |
| mallory | evil.example | none |

> **Tell participants**
> - Two organisations, two trust levels. This is **federation**.
> - `agents` lists named agents. `trusted_domains` covers everyone from a domain, so dave needs no entry.
> - The policy is a **file**, not code. It can be reviewed, versioned and audited.

### 5.2 The gateway

Open `gateway.py` and go to `invoke()`.

| Stage | Code | A failure gives |
|---|---|---|
| 1 Identity | `verify_envelope` | 401 `unknown_did`, `stale`, `bad_signature` |
| 2 Replay | `seen_nonces` | 401 `replay` |
| 3 Trust | `trust_level`, then skill and size checks | 403 `untrusted`, `denylisted`, `forbidden_skill`, `unknown_skill`; 413 `too_long` |
| 4 Forward | `acp.run_sync(...)` | 502 `acp_error` |

> **Tell participants**
> - The checks run from cheapest to most expensive. The model is called **last**, so refused requests cost nothing.
> - Every denial goes through `deny()`, which also writes the audit log.
> - **401** means "we do not know who you are". **403** means "we know you, and the answer is no".

---

## Step 6: Start the gateway and make one call

Terminal 2:

```bash
python gateway.py
```

**Expected:** `Trust Gateway on http://127.0.0.1:8000  (POST /v1/invoke)`.

Terminal 3:

```bash
python client.py ask alice ask "What is a DID in one sentence?"
```

**Expected:** `200` and

```json
{ "decision": "allow", "level": "internal", "trust_source": "explicit entry", "agent": "qa_agent", "output": "..." }
```

> **Tell participants:** `ask alice ask ...` means "sign as alice, use the skill `ask`". The gateway mapped the skill to `qa_agent`, and told us **why** it allowed the call (`trust_source`).

---

## Step 7: The ten scenarios

```bash
python client.py scenarios
```

**Expected:** ten `PASS` lines and `10/10 scenarios behaved as the trust model expects`. This took 3 of 3 runs. The wording of the answers varies.

| # | Scenario | Result | Layer |
|---|---|---|---|
| 1 | alice (internal) asks | ALLOW 200 | |
| 2 | alice summarises | ALLOW 200 | |
| 3 | bob (partner) asks | ALLOW 200 | |
| 4 | bob tries `summarize` | DENY 403 `forbidden_skill` | Authorization |
| 5 | dave, not listed, same domain as bob | ALLOW 200 as partner | Federation |
| 6 | mallory, DID not published | DENY 401 `unknown_did` | Identity |
| 7 | message edited after signing | DENY 401 `bad_signature` | Integrity |
| 8 | same message sent twice | DENY 401 `replay` | Replay protection |
| 9 | bob sends 600 characters | DENY 413 `too_long` | Authorization |
| 10 | alice with an hour-old timestamp | DENY 401 `stale` | Freshness |

Open the gateway terminal. The `401`, `403` and `413` lines are the gateway refusing requests on purpose. They are not errors.

> **Tell participants**
> - **4:** bob is who he says he is, but he is not allowed this skill. Identity and permission are separate questions.
> - **5:** dave never appears in the policy. His **domain** is trusted, so he gets the domain's level. Think about what that saves, and what it risks (see Step 10).
> - **7:** the text was changed **after** signing, so the signature no longer matches. The gateway never has to guess what was changed.
> - **8:** the first copy is allowed and the second is refused. A recorded request cannot be played back.
> - **10:** the timestamp window is 5 minutes.

---

## Step 8: The audit log

```bash
python client.py audit
```

**Expected:** one line per decision, with time, agent, skill, `ALLOW` or `DENY`, code and reason:

```
06:16:39  dave     ask        ALLOW ok               domain org-b.example -> qa_agent
06:16:39  mallory  ask        DENY  unknown_did      DID could not be resolved
06:16:39  alice    ask        DENY  bad_signature    signature does not match the DID's public key
```

> **Tell participants**
> - Allowed **and** denied calls are recorded, with the reason. This is how you answer "who did what, and why was it allowed?"
> - The raw file is `audit.log.jsonl`, one JSON object per line, ready for a log tool.
> - It is a plain file, so anyone who can write to it can change it. A real system sends logs somewhere the gateway cannot edit.

---

## Step 9: Change the policy without restarting

The gateway reads `trust_policy.json` on **every request**.

### 9.1 Block dave

In `trust_policy.json`, change `"denylist": []` to:

```json
"denylist": ["did:wba:org-b.example:agents:dave"]
```

Save, then:

```bash
python client.py ask dave ask "What is zero trust in one sentence?"
```

**Expected:** `403` with `"code": "denylisted"`. Undo the edit and the same command returns `200`.

### 9.2 Raise bob's limit

Change `"max_input_chars": 500` (partner) to `1000`, save, then send 600 characters:

```bash
python client.py ask bob ask "$(printf 'x%.0s' {1..600})"
```

**Expected:** `200`. Before the change, scenario 9 refused the same size. **Put the policy back to 500.**

> **Tell participants:** policy is data, so a security team can change it without touching code. The cost is that **anyone who can edit the file changes who is trusted**. Protect it like code.

---

## Step 10: Where this model stops

The demo is a teaching model. Use these checks to show participants what it does **not** cover.

### 10.1 Bad input crashes the gateway

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://127.0.0.1:8000/v1/invoke \
  -H 'Content-Type: application/json' \
  -d '{"did":"did:wba:org-a.example:agents:alice","skill":"ask","text":"hi","timestamp":"abc","nonce":"n1","signature":"AAAA"}'
```

**Expected:** `Internal Server Error`, `HTTP 500`. The request is refused, but with a crash. The gateway terminal shows a `TypeError`, and **nothing is written to the audit log**.

Compare with a request that is simply missing fields:

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://127.0.0.1:8000/v1/invoke \
  -H 'Content-Type: application/json' -d '{"did":"x"}'
```

**Expected:** `400` with `bad_request`, and an audit line.

> **Tell participants**
> - The gateway **fails closed**: the bad request did not get through.
> - But a crash is not a decision. It left no record, so an attacker probing with odd input is invisible in the audit log.
> - Validate the **type** of every field before using it. The same crash happens with a signed request whose `text` is a number (tested).

### 10.2 The agent behind the gateway is down

Stop the ACP agent in terminal 1 (`Ctrl+C`), then:

```bash
python client.py ask alice ask "hello"
```

**Expected:** `502`, `"code": "acp_error"`, `ACP call failed: All connection attempts failed`.

Restart the agent with `python acp_agent.py`.

> **Tell participants**
> - A failure behind the gateway is reported as a failure, and logged as a `deny` with code `acp_error`.
> - ACP answers HTTP **200** even when an agent crashes, and puts the failure in the run's status. The gateway checks `run.status`, so it is not fooled. A client that only looks at the HTTP code would be.
> - The caller also sees the error text. For outside callers, log the detail and send a shorter message.

### 10.3 Discussion points (tested with a script, no commands here)

| Probe | Result | Lesson |
|---|---|---|
| mallory signs a request as **alice**, with mallory's key | 401 `bad_signature` | A DID is not enough. The signature must match the **registered** key |
| mallory publishes her own DID | 403 `untrusted` | Being known is not being trusted |
| A new agent `eve` publishes a DID under `org-b.example` | **200**, allowed as a partner | Domain trust is only as strong as proof of who controls the domain. Real ANP fetches the document from the domain over HTTPS. Our folder cannot prove that |
| `skill` is `delete_everything` | 403 `unknown_skill` | Unknown skills are refused, not guessed |

---

## Wrap-up

Stop both servers with `Ctrl+C`, and run `rm -f audit.log.jsonl` before the next group.

**Key points**
1. ACP answers *how* to call an agent. It does not decide who may.
2. Identity is a DID plus a signature checked against a public key.
3. Timestamp and nonce stop old requests being replayed.
4. A trust policy turns "who" into "what they may do". It should be data you can review.
5. Log every decision, allowed or denied, with the reason.
6. Check the edges: bad input, a down agent, and who vouches for a domain.

**Questions to ask participants**
1. Dave is allowed because of his domain. When is that a good rule, and when is it dangerous?
2. What would you add to make the audit log trustworthy?
3. ACP merged into A2A. What would you keep from this gateway if you moved the agent to A2A?
4. The nonce list is held in memory. What happens when the gateway restarts, or when there are two gateways?

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `cannot import name 'LoggingHandler'` | Apply the fix at the top, then `python -m pip install -r requirements.txt` |
| `No module named ...` | Activate `.venv` in this terminal and install the requirements |
| `502 acp_error` with `Connection error` | `GROQ_API_KEY` is empty or wrong. Fix `.env`, then restart `acp_agent.py` |
| `502 acp_error` with `All connection attempts failed` | The ACP agent is not running |
| `ConnectError` from the client | The gateway or the ACP agent is not running |
| `model_not_found` | Set `GROQ_MODEL=openai/gpt-oss-20b` in `.env` and restart `acp_agent.py` |
| `unknown_did` for alice, bob or dave | Run `python identity.py` |
| Scenarios 1, 2, 3 or 5 show FAIL | The ACP agent is failing. Fix that first |
| `.env` or code edits have no effect | Restart that script. Only the policy file is re-read on each request |
| Port 8000 or 8001 in use | Stop the old process, or change the port in `gateway.py`, `acp_agent.py` and `client.py` |
| `401` or invalid key from Groq | Create a new key at https://console.groq.com/keys |
| `429` from Groq | Wait a minute. This demo has no Bedrock fallback |

**Differences from `Readme.md`:** it is written for Windows, asks you to create a new `demo1-acp-anp-trust` folder (not needed, use the existing one), says Python 3.10 or newer (3.11 is needed), and says the requirements are pinned (they were not, until the fix above). It lists the file as `README.md`, but the file is `Readme.md`.
