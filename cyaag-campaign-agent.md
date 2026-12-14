# AGNI Campaign Orchestration: Agentic Campaign Creation Plan

- **Status:** Proposed. No application code has changed.
- **Date:** 2026-12-14
- **Reads with:** `agent-flow-design.md` (workflow example), `cYAAG_Campaign_Creation_End_State_Architecture.md` (target design), `docs/agentic-fundraising-mvp-review.md` (participant-side review)
- **Code basis:** `wheels-bff` @ `main` (`38063e7`), `wheels-ui` @ `dev` (`69d957e`). Read, not run.

A campaign director describes a goal to AGNI. Subagents with specific roles turn it into a reviewable campaign package. People approve it, and platform services publish it.

## 1. What "fully agentic" means here

| Agents do | Platform services do | People do |
|---|---|---|
| Extract, plan, draft, check, explain, ask for missing inputs, revise on feedback | Hold run state, order the steps, validate, save, publish, calculate | Confirm the strategy, approve the package, publish, verify outcomes |

The director can work entirely in conversation. **Approve and publish are buttons, never AGNI tools.**

## 2. Review of the end-state design

**Keep as designed**

- Deterministic orchestration. The workflow controller is not an agent.
- Versioned proposals in a common envelope, with sources and assumptions.
- Human gates bound to an exact package version. Silence is not approval.
- Separate states for money received, schools funded, schools enabled and children reached.

**Change for this platform**

| Design says | Recommendation | Why |
|---|---|---|
| A2 to A6 run in parallel | Run A2 first, then A3, A4, A5 in parallel, then A6 | Parallel branches would invent mission IDs to reconcile later, and A6 needs A3 segments and A5 claim definitions. Costs some speed. |
| Several named approvers (Director, Impact Lead, etc.) | Start with `ADMIN` approving every section; add section sign-off later | The platform has only platform admin, community manager and per-campaign admin. |
| Intake reads source documents | Start with pasted text | There is no document parsing or ingestion. |
| Durable workflow engine | Postgres run state plus a queue | Enough for one workflow, with no new platform to operate. |
| Nine agents | Seven at launch (A1 to A7); A8 and A9 after launch | A8 and A9 need missions and verified data that do not exist yet. |
| Quality measured by review metrics | Also add a fixed evaluation set before release | `eval/` already uses promptfoo. |

## 3. Current state and gaps

| Needed | Today | Gap |
|---|---|---|
| Orchestration | AGNI: one Bedrock tool loop, 4 rounds, no saved state | No runs, steps, retries or approval waits |
| Subagents | None. A separate email composer makes single drafting calls | All roles are new |
| Campaign record | `Campaign` with title, description, dates, one `targetAmount` (no currency), status | No goals, assumptions or versions |
| Missions and tasks | `CampaignMilestone` (flat) | No hierarchy, owners, dependencies or evidence |
| Creation | Admin-only `POST /campaigns`; UI has form, preview, publish | Good base. No DTO validation, not idempotent |
| Approvals and audit | None | New |
| Impact evidence | `ImpactMetric`, `CampaignReport` | No school registry, allocation or verification |
| Background work | `@nestjs/schedule`, in-process events | No durable jobs |
| Participant flow | Hard-coded to Mission Schools (slug, $365 / ₹35,000, 500 points) | **A newly created campaign cannot run its own contribution flow** |

The last row matters most. Agents can create a campaign record, but it will not be fully usable until price, options and copy come from campaign configuration (the "blueprint" in the earlier review).

### Fix before any agent work

1. **Unguarded admin endpoints.** In `auth.controller.ts`, `GET admin/all-users`, `GET admin/user/:id/points-breakdown`, `DELETE admin/user/:id` and `DELETE admin/event/:slug/participant/:phone` check only for a login. Any signed-in user can read or delete other users.
2. **AGNI tool scope.** Every caller of `/recommendations/ask` gets `join_campaign`. Director tools must never reach that endpoint.
3. **Open request bodies.** Campaign create and update accept untyped bodies.
4. **The AGNI issues from the last review**, mainly lost referral credit on join.

## 4. Orchestration layer

```mermaid
flowchart TB
    D["Director: AGNI chat and review workspace"] --> API["/campaign-runs API (admin only)"]
    API --> ORC["Orchestrator: state machine, gates, retries"]
    ORC --> DB[("Runs, tasks, proposals, approvals, events")]
    ORC --> Q["Job queue"]
    Q --> W["Agent runner: prompt, tools, output schema, limits"]
    W --> BR["Bedrock"]
    W --> ORC
    ORC --> V["Validators: schema, arithmetic, references, permissions"]
    ORC --> PUB["Publish service"]
    PUB --> CS["Existing CampaignsService and new mission service"]
```

**AGNI is the voice of the orchestrator, not the orchestrator.** A director-mode AGNI gets these tools only:

| Tool | Effect |
|---|---|
| `start_campaign_run` | Creates a run from the brief |
| `get_run_status` | Reports progress and blockers |
| `answer_question` | Records a missing input |
| `request_revision` | Reopens one section with feedback |
| `show_package` | Opens the review workspace |

**Modules to add**

- `modules/agents`: one runner shared by all roles (Bedrock Converse, forced structured output, retry, token and step limits, logging). No agent framework needed.
- `modules/campaign-runs`: orchestrator, API, approvals.
- `modules/missions`: mission and task records.

**Tables to add** (all additive): `CampaignRun`, `AgentTask`, `AgentProposal`, `RunApproval`, `RunEvent`, `CampaignMission`, `CampaignTask`.

**Run states:** `DRAFT → INTAKE_REVIEW → PLANNING → VALIDATION → AWAITING_APPROVAL → APPROVED → PUBLISHING → PUBLISHED`, plus `NEEDS_INPUT`, `REVISION_REQUIRED`, `ON_HOLD`, `REJECTED`, `FAILED`, `CANCELLED`.

**Hosting constraint.** The backend deploys to AWS App Runner, which throttles CPU on instances with no active requests. Do not run agent jobs as fire-and-forget work inside the API process. Proposed: SQS plus a small worker (Lambda or separate service) that calls an internal authenticated endpoint, one agent step per request. Confirm before building.

**Models.** AGNI chat stays on Claude Haiku 4.5. Use a Sonnet-class model for the strategist, mission planner and reviewer, chosen by the evaluation set. Confirm model availability in the Bedrock region.

## 5. Subagents

Each gets only the context and tools for its job. None can write campaign records, send messages or move money.

| ID | Subagent | Reads | Produces | Tools | Reviewer |
|---|---|---|---|---|---|
| A1 | Campaign Strategist | Brief, approved policies | Goals, targets, assumptions, blocking questions | Arithmetic check, past campaigns | Director |
| A2 | Mission Planner | Approved strategy | Mission tree, tasks, owner roles, dependencies | Mission templates, graph check | Director, mission leads |
| A3 | Mobilization Planner | Strategy, missions | Segments, journeys, contribution options | Aggregate participation stats (no personal data) | Partnerships lead |
| A4 | School Enablement Planner | Strategy, missions, EduPyramids method | Readiness to evidence stages, capacity risks | Method and policy lookup | Program lead |
| A5 | Impact Planner | Strategy, missions | Metrics, evidence, verifier roles | Metric definitions | Impact lead |
| A6 | Communications Planner | Strategy, segments, approved claims | Landing copy, invitations, outreach drafts | Claim lookup, existing composer | Communications lead |
| A7 | Consistency Reviewer | All proposals, validator results | Issues with severity and blocking flag | Read-only | Director |

**Post-launch:** A8 Mission Coordinator and A9 Impact Analyst, triggered by events. **Participant AGNI** stays a separate, lower-privilege assistant that will read published missions.

## 6. Workflow

| Step | What happens | Agent or system | Human |
|---|---|---|---|
| 1. Brief | Director describes the goal to AGNI | AGNI starts a run; A1 extracts and asks blocking questions | Answers |
| 2. Strategy | Goals and assumptions drafted | A1; validators check figures | **Gate 1:** confirms strategy |
| 3. Missions | Goal broken down | A2; graph check | Can edit |
| 4. Specialist plans | Three plans in parallel | A3, A4, A5 | Can inspect |
| 5. Communications | Drafted from approved facts | A6 | Can edit |
| 6. Assemble and check | One versioned package | Validators, then A7 | Resolves blockers |
| 7. Approve | Exact version signed off | System records approval | **Gate 2:** approves, revises or rejects |
| 8. Publish | Records created once | Publish service with idempotency key | **Gate 3:** presses Publish |
| 9. Run and improve | Events trigger recommendations | A8, A9 | Decides |

```mermaid
flowchart TD
    A["Brief"] --> B["A1 Strategist"] --> G1{"Gate 1: strategy confirmed"}
    G1 --> C["A2 Mission Planner"]
    C --> D["A3 Mobilization"]
    C --> E["A4 Enablement"]
    C --> F["A5 Impact"]
    D --> H["A6 Communications"]
    E --> H
    F --> H
    H --> I["Validators and A7 Reviewer"] --> G2{"Gate 2: package approved"}
    G2 -->|revise| R["Rerun affected agents only"]
    R --> I
    G2 -->|approved| P{"Gate 3: publish"} --> L["Live campaign and missions"]
```

A revision to strategy reruns A2 onward and cancels earlier approvals. A revision to one plan reruns that plan, anything that reads it, and A7.

## 7. Worked example: Future-Ready Children

**Director:** "Help 5 million children become future-ready by enabling 10,000 schools with the EduPyramids method, at $365 per school."

| Stage | Output |
|---|---|
| A1 | 10,000 schools, 5,000,000 children (500 per school average), $3,650,000. Asks for owner, geography and timeline. |
| A2 | Fund Schools, Mobilize People, Engage Organizations, Enable Schools, Verify Impact, Amplify. Example: alumni mission to raise $3,650. |
| A3 | Alumni, donor, corporate, volunteer and school-champion journeys. Pilot counts marked as suggestions. |
| A4 | Funded → readiness → partner assigned → enabled → evidence → verified. Partner capacity flagged unknown. |
| A5 | Funds received, schools funded, schools enabled and children reached kept separate. |
| A6 | Landing copy calling $3,650 funding for 10 school equivalents, not 10 enabled schools. |
| A7 | Blocks approval while the owner or evidence standard is missing. |

## 8. Delivery plan

| Phase | Scope | Done when |
|---|---|---|
| **0. Safety** | Section 3 fixes, DTOs, tests for join and publish | Non-admins get 403; referral credit works through AGNI |
| **1. Draft with AGNI** | Agent runner and A1; output pre-fills the existing Create Campaign form and preview | A director goes from brief to draft campaign, publishing manually. No new workflow tables. |
| **2. Orchestrator** | Runs, proposals, gates, queue; A2 and A7; mission tables; review workspace | A run survives a restart; a failed step retries alone; publishing twice creates one campaign |
| **3. Full planning team** | A3 to A6, partial revision, director AGNI tools | All plans complete; a false "funds equal enabled schools" claim is blocked |
| **4. Campaign configuration** | Blueprint replaces hard-coded Mission Schools values | A second campaign accepts contributions with no code change |
| **5. After launch** | A8, A9, evidence and verification records | Recommendations come from events; nothing changes state without a person |

Phase 1 is the smallest release that shows value. Phase 4 can run alongside phases 2 and 3, and is required before a generated campaign can raise money.

**Every phase:** behind a feature flag, additive migrations only, per-run cost cap, manual campaign creation keeps working if AI is unavailable. Deployed `dist/` is committed, so rebuild after source changes.

## 9. Decisions needed

| # | Decision | Suggested default | Needed by |
|---|---|---|---|
| 1 | Who can start, approve and publish a run? | `ADMIN` for all three | Phase 1 |
| 2 | Queue and worker choice | SQS plus Lambda | Phase 2 |
| 3 | Which EduPyramids and policy text is approved source material? | Named content owner supplies it | Phase 1 |
| 4 | Target currency, with PayPal in USD and Razorpay in INR | USD goal, shown separately by currency | Phase 4 |
| 5 | Per-run spending cap | Set after measuring Phase 1 | Phase 2 |
| 6 | Pilot geography and timeline | None assumed | Phase 3 |
| 7 | Evidence standard for "school enabled" | Impact lead defines it | Phase 5 |
