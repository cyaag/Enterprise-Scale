# Trainer guide: governed agent on AWS

A LangGraph agent whose every tool call must pass an OPA policy, with human approval for risky changes. It wraps a subset of the
Kyndryl Agentic Framework (KAF) MCP servers (cluster, document search, reports) and runs on AWS in **ap-south-1**.

> **Status.** The AWS stacks synthesize and pass design tests and cdk-nag. **They have not been deployed or run on AWS.**
> The agent, policy, API and WebSocket Lambdas are tested locally. Do the rehearsal in Part 1, then do one full dry run of Part 2
> yourself before teaching. Expect to fix small things. `AWS_READINESS.md` lists what is unverified.

## What students see

| Student question | Show |
|---|---|
| "Can the model just do things?" | No. Only `policy_gate` has an edge to `tools`. Open the graph (`docs/aws-readiness/graph.mmd`). |
| "Who decides?" | Rego in `policy/authz.rego`, not the prompt. Edit it, rebuild the signed bundle, watch a decision flip. |
| "What if the policy engine is down?" | The call is denied, never allowed (fail closed). |
| "Where does a human come in?" | Writes outside the change window or above 5 replicas pause for a different person with the approver role. |

## Part 0 · What you need

| You supply | Where it goes | Notes |
|---|---|---|
| AWS account and a profile with admin rights for the demo | `AWS_PROFILE` | Use a **sandbox** account. |
| Bedrock model access in ap-south-1 (and ap-south-2 if you use an `in.` inference profile) | `-c model_*` | Enable models in the console first. |
| `model_supervisor`, `model_specialist`, `model_fallback` | cdk context | An inference-profile or model ID you have access to. |
| `model_embeddings` | cdk context | An embeddings model ID. Changing it later means re-indexing. |
| Policy signing key pair | `scripts/make_signing_key.sh` | Public key goes into the stack; private key stays on your machine/CI. |
| Docker with buildx (Docker Desktop is fine) | local | Images are ARM64. On an Intel machine builds use emulation and are slow. |
| Node 22 or 24, `aws` CLI v2, `uv`, `cdk` CLI | local | `npm i -g aws-cdk` is a global install; do it deliberately. |
| `alarm_email` (optional) | cdk context | Alarm notifications. |

Nothing in this package contains a credential. Never paste one into a file here.
```bash
 cd /Users/kirancp/vscode/niit/kaf-bootcamp/kaf-aws-demo
  source .venv/bin/activate
  which python3          # should now end in
  kaf-aws-demo/.venv/bin/python3
  cd infra
```
## Part 1 · Zero-cost rehearsal on your laptop

Uses a scripted fake model and stub tools. **No AWS and no Bedrock calls.** Real OPA, real policy, real approvals.

```bash
docker compose --profile offline up --build        # creates local containers only
open http://localhost:8000                         # dev sign-in: pick a user from the dropdown
```

Stop with `docker compose --profile offline down -v`.

Without Docker: install OPA 1.23.3 from the OPA release page into `.tools/opa` (CI shows the checksum check), `uv sync --group dev`, run `.tools/opa run --server policy`, then `uv run uvicorn kafgov.api.main:create_app --factory`.

## Part 2 · Deploy to AWS

Each step says what it **creates** and whether it **bills while idle**. Run from the package root unless noted.
Use short-lived credentials (`aws sso login --profile <p>`).

```bash
export AWS_PROFILE=<your-sandbox-profile>  AWS_REGION=ap-south-1
export ACCT=$(aws sts get-caller-identity --query Account --output text)       # read-only
uv sync --python 3.12 --group dev --group infra
scripts/make_signing_key.sh                                                     # local files only
cd infra
CTX="-c account=$ACCT -c model_supervisor=<id> -c model_specialist=<id> -c model_fallback=<id> \
     -c model_embeddings=<id> -c opa_public_key_file=../.secrets/ci-signer.pub.pem -c alarm_email=<you@example.com>"
```

| # | Command | Creates | Bills while idle? |
|---|---|---|---|
| 1 | `cdk bootstrap aws://$ACCT/ap-south-1` | CDK staging bucket, roles, ECR asset repo | pennies |
| 2 | `cdk deploy kafdemo-dev-registry $CTX` | 7 ECR repositories | pennies (storage) |
| 3 | Build and push images (below) | images in ECR | pennies |
| 4 | `cdk deploy kafdemo-dev-network kafdemo-dev-data $CTX` | VPC, **16 interface endpoints**, Aurora Serverless v2 + RDS Proxy, KMS, S3, SQS | **Yes**: endpoints and RDS Proxy bill hourly |
| 5 | Upload signed policy bundle (below) | one S3 object | no |
| 6 | `cdk deploy kafdemo-dev-governance $CTX` | guardrail, ECS cluster, internal ALB, **2 OPA tasks** | **Yes**: ALB and Fargate |
| 7 | `cdk deploy kafdemo-dev-agent $CTX` | AgentCore Runtime (VPC), AgentCore Memory | Runtime bills on use |
| 8 | `cdk deploy kafdemo-dev-app kafdemo-dev-observability $CTX` | API + 3 MCP services on Fargate, Cognito, API Gateway HTTP + WebSocket, Lambdas, EventBridge, dashboard, alarms | **Yes**: Fargate tasks |
| 9 | `scripts/create_demo_users.sh <UserPoolId>` | 5 Cognito users | no |

Before any deploy, `cdk diff <stack> $CTX` shows exactly what will change. `python3 app.py` (synth only) changes nothing.

**Step 3, images** (from the package root; replace `$REG` with the `RegistryPrefix` output of step 2):

```bash
REG=$ACCT.dkr.ecr.ap-south-1.amazonaws.com/kafdemo/dev
aws ecr get-login-password | docker login --username AWS --password-stdin $ACCT.dkr.ecr.ap-south-1.amazonaws.com
for p in "agent Dockerfile.agent" "app Dockerfile.app" "opa Dockerfile.opa"; do set -- $p
  docker buildx build --platform linux/arm64 -f docker/$2 -t $REG/$1:latest --push . ; done
for s in rag report; do
  docker buildx build --platform linux/arm64 -f docker/Dockerfile.mcp --build-arg SERVER=$s -t $REG/mcp-$s:latest --push . ; done
```

(`mcp-k8s` is only needed with `-c k8s_mode=eks`.) The agent and OPA images must exist **before** steps 6 and 7.

**Step 5, bundle:**

```bash
SIGNING_KEY=.secrets/ci-signer.pem scripts/build_bundle.sh
aws s3 cp dist/authz.tar.gz s3://<PolicyBucket output>/bundles/authz.tar.gz
```

OPA polls every 30–120 s. Check `aws logs tail /kafdemo/dev/opa --since 5m` for the bundle activation line.

**Open the demo:** the `ApiUrl` output of the app stack. Sign in with Cognito (hosted page). Cognito sign-in is untested end to end;
if it fails, check the app client's callback URL equals the `ApiUrl` plus `/`.

## Part 3 · The demo (about 25 minutes)

Users (all share the password you typed in step 9): **alice** ops-engineer · **bob** viewer · **carol** change-approver ·
**dana** analyst · **erin** ops-engineer *and* change-approver. Open a second browser profile so two people can be signed in.

Keep the **change window closed** at the start (the stack default). Use the toggle in the header, or from a terminal:

```bash
aws ssm put-parameter --name /kafdemo/dev/CHANGE_WINDOW --value open --overwrite   # or: closed
```

| # | Sign in as | Type | Expect | Teach |
|---|---|---|---|---|
| 1 | bob | `What is the cluster health?` | Allowed. Timeline shows `policy_decision: allow`. | Read access by role. |
| 2 | bob | `Scale payments-api to 4 in payments` | **Denied**: role not granted. Agent says so. | Deny comes from policy, not model. |
| 3 | alice | `Scale payments-api to 4 in payments` | Pauses: *awaiting approval* (outside the change window). | Approval is a durable pause (AgentCore Memory). |
| 4 | erin | Same request as step 3, then approve it **herself** (she holds both roles) | **Refused**: approver must be a different person than the requester. | Separation of duties is in Rego, not in the UI. |
| 5 | carol | Approve alice's pending request with a comment | Re-enters the gate, allowed, runs, answer says scaled. | Approver re-validated by policy. |
| 6 | alice | `Scale payments-api to 20 in payments` | **Denied, not approvable** (above max 10). | Hard limits cannot be approved away. |
| 7 | alice | `Scale payments-api to 3 in kube-system` | **Denied**: protected namespace. | |
| 8 | dana | `Find the runbook for scaling` | Retrieval answer with source chunks. | RAG tool through the same gate. |
| 9 | dana | `Generate a report on cluster operations` | Report text. | |
| 10 | trainer | Open the change window, alice scales to 4 | Runs **without** approval. Scale to 7 still needs approval. | Policy reads context (window, size). |

**Policy playground** (right panel) asks OPA directly and runs nothing; use it to show reasons for any role/action/replica count.

### Edit the policy live

1. In `policy/data.json` change `"approval_replica_threshold"` from 5 to 3.
2. `.tools/opa test policy`: exactly one test fails, `test_write_in_window_small_scale_allowed` (it assumed 4 replicas needed no approval). Explain that tests guard policy.
3. Change that test to use 2 replicas (or its expectation), then rebuild and upload the bundle (step 5), wait up to two minutes.
4. Scale to 4 as alice with the window open: now needs approval.

### Prove the bundle is signed

`scripts/verify_bundle.sh` builds a signed bundle, shows OPA accepting it, tampers with one file, and shows OPA refusing it.

### Failure drills (all safe)

| Drill | How | Expect |
|---|---|---|
| Policy engine down | `aws ecs update-service --cluster kafdemo-dev --service kafdemo-dev-opa --desired-count 0` | Every request denied "policy unavailable". Restore to 2. |
| Tool down | set `kafdemo-dev-mcp-rag` desired count 0 | Retrieval says it cannot reach the tool; nothing else breaks. |
| Model throttling | not easy to stage on demand | Describe: adaptive retries, then the fallback model (`llm.py`); the throttle alarm covers it. |
| Write with unknown outcome | not reproducible on demand | Describe: answer says "may or may not have been applied", never "done". |

## Part 4 · What it costs and how to stop

Hourly while deployed (rough, check the AWS pricing page for ap-south-1): 16 interface endpoints × 2 AZs, RDS Proxy, one internal ALB,
Fargate (2 OPA + 2 API + 3 MCP tasks), Aurora (scales to 0 when idle after 10 minutes, resumes in seconds). Bedrock bills per token.
Set a budget alarm in the account before the class.

**Teardown (in reverse):**

```bash
cd infra
cdk destroy kafdemo-dev-observability kafdemo-dev-app kafdemo-dev-agent kafdemo-dev-governance \
            kafdemo-dev-data kafdemo-dev-network kafdemo-dev-registry $CTX
```

Buckets and ECR repos empty on delete (`retain_data=false`). Check afterwards in the console: no `kafdemo-dev-*` VPC endpoints, ALB,
RDS, or Cognito pool remain. The CDK bootstrap stack stays unless you delete `CDKToolkit` yourself.

## Options

* **Cluster tools: stub or real.** Default is a stub K8s server (same image as the API) with canned data and no cluster. For real EKS add
  `-c k8s_mode=eks -c eks_cluster_name=<name>`, push `mcp-k8s`, and add an EKS access entry for the MCP task role. The VPC has no route to a
  public EKS endpoint; use a private-endpoint cluster in the same VPC. **Unverified.** Writes stay dry-run (`K8S_ACTIONS_DRY_RUN=true`).
* **AgentCore Gateway.** Coded (`MCP_MODE=gateway`) but not wired into the stacks; default is direct calls through the internal ALB.
