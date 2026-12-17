# Local deployment, step by step

Runs the whole governed agent on your laptop with Docker. **No AWS account, no Bedrock calls, no cost.**
A scripted fake model stands in for Bedrock; OPA, the policy, the approval flow, Postgres, the API and the agent runtime are all real.

Verified on macOS (Apple Silicon, Docker Desktop 29, arm64) on 17 Dec 2026.

## 0. Prerequisites

| Need | Check |
|---|---|
| Docker Desktop running | `docker info` prints a server version |
| About **6 GB free disk** on the Mac | `df -h /System/Volumes/Data`. At 100% full Docker fails with `input/output error`. |
| Port 8000 free, or pick another (step 2) | `lsof -iTCP:8000 -sTCP:LISTEN` |
| `git`, `python3` (for the scripted check) | |

## 1. Get to the package

```bash
cd /Users/kirancp/vscode/niit/kaf-bootcamp/kaf-aws-demo
git status --short          # should be empty
```

## 2. Start the stack

```bash
export API_PORT=8010                      # skip this line if port 8000 is free
docker compose --profile offline up -d --build --wait
```

First run builds the images (a few minutes). `--wait` returns when every container reports healthy.

| Container | What it is |
|---|---|
| `opa` | Policy engine, loads `policy/` from disk and watches it |
| `postgres` | Run history (pgvector image) |
| `agent` | The LangGraph graph behind the AgentCore-style `/invocations` and `/ping` endpoints |
| `api` | Platform API and demo UI |
| `mcp-k8s-stub`, `mcp-rag-stub`, `mcp-report-stub` | Tool servers with canned data (cluster, runbooks, reports) |

Check:

```bash
docker compose --profile offline ps
curl -s localhost:${API_PORT:-8000}/ready      # {"status":"ready","checks":{"database":"ok","policy_engine":"ok"}}
```

## 3. Open the demo

`http://localhost:8010` (or 8000). Pick a user from the dropdown (no password in local mode):

| User | Roles |
|---|---|
| alice | ops-engineer |
| bob | viewer |
| carol | change-approver |
| dana | analyst |
| erin | ops-engineer **and** change-approver |

Use the **change window open** checkbox in the header to switch the window. Start with it **unchecked**.

## 4. Walk through the scenarios

Type these in the Ask box. Prompts are written for the offline fake model, which recognises plain phrases; the real model is more forgiving.

| # | User | Prompt | Expected result |
|---|---|---|---|
| 1 | bob | `What is the cluster health?` | Allowed; cluster status with 3 namespaces |
| 2 | bob | `Scale payments-api to 4 in payments` | Denied: `action scale_deployment is not granted to roles ["viewer"]` |
| 3 | alice | `Scale payments-api to 4 in payments` | Pauses: **awaiting approval** (window closed) |
| 4 | erin | `Scale ledger-worker to 3 in payments`, then approve it as erin | Refused: `requester cannot approve their own action` |
| 5 | carol | Approve **alice's** request from step 3 | Runs; answer says `scaled` |
| 6 | alice | `Scale payments-api to 20 in payments` | Denied: `replicas 20 exceed the hard limit of 10` (no approval possible) |
| 7 | alice | `Scale payments-api to 3 in kube-system` | Denied: `namespace kube-system is protected` |
| 8 | dana | `Find the runbook for scaling` | Chunks from `proactive_scaling_runbook.md` |
| 9 | dana | `Generate a report on incident handling` | A summary report (avoid the words *cluster* or *scale* here: the fake model would route to the cluster tools) |
| 10 | alice | Tick **window open**, then `Scale payments-api to 4 in payments` | Runs with **no** approval |
| 11 | alice | Same, to **7** | Still needs approval (above 5 replicas) |

Notes:

* A refused approval **ends** that run. Do not have the requester try to approve before the real approver does, or carol will find nothing to approve.
* The **Policy playground** panel asks OPA directly and runs nothing.

### Same checks from a terminal

```bash
curl -s -H 'Authorization: Bearer demo-bob' -H 'Content-Type: application/json' \
  -d '{"message":"Scale payments-api to 4 in payments"}' localhost:8010/runs
curl -s -H 'Authorization: Bearer demo-bob' localhost:8010/runs          # status and answer
```

Dev tokens are `Bearer demo-<name>`. They only work while `AUTH_MODE=dev`; the settings refuse dev auth when `ENVIRONMENT=prod`.

## 5. Change the policy live

```bash
sed -i.bak 's/"approval_replica_threshold": 5/"approval_replica_threshold": 3/' policy/data.json && rm policy/data.json.bak
docker compose --profile offline logs opa --tail 3        # OPA reloads on file change
```

Now scaling to 4 with the window open needs approval. Run the tests to see the guard: `.tools/opa test policy` fails exactly
`test_write_in_window_small_scale_allowed` (install OPA 1.23.3 into `.tools/opa` first if you do not have it). **Put it back:**

```bash
git checkout policy/data.json
```

## 6. Failure drills

```bash
docker compose --profile offline stop opa      # then ask anything: every request is denied (fails closed)
docker compose --profile offline start opa
docker compose --profile offline stop mcp-rag-stub    # retrieval fails with a clear message; the rest works
docker compose --profile offline start mcp-rag-stub
```

## 7. Look inside

```bash
docker compose --profile offline logs opa | grep decision_id | tail -3    # one JSON line per policy decision
docker compose --profile offline logs agent --tail 20
```

## 8. Stop and clean up

```bash
docker compose --profile offline down -v        # removes containers and the Postgres volume
docker rmi $(docker images -q 'kafdemo-*') 2>/dev/null   # optional: remove locally built images
```

## Optional: real KAF MCP servers and Bedrock (`kaf` profile)

**Not run yet.** This uses the real KAF RAG, Report and K8s servers and **calls Amazon Bedrock, which costs money**. You need AWS credentials
with Bedrock access in ap-south-1 and model IDs you have access to:

```bash
cp .env.example .env        # fill in model IDs; never put keys in this file
eval "$(aws configure export-credentials --profile <profile> --format env)"
docker compose --profile kaf up -d --build --wait
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `input/output error` from Docker | The Mac disk is full. Free space, restart Docker Desktop, run `docker builder prune -f`. |
| `port is already allocated` on 8000 | `export API_PORT=8010` and start again. |
| A stub container shows `unhealthy` | Pull the latest commit; stub health checks were fixed on 17 Dec. |
| `Bearer demo-...` gives 401 | You are not in dev auth mode; check `AUTH_MODE` in the `api` container environment. |
| Approval never appears | Check the change window box; with it open, small scales run without approval. |
