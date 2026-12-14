# AGNI Campaign Orchestration: Agentic Campaign Creation Plan

- **Status:** Proposed. No application code has changed.
- **Date:** 2026-12-14
- **Reads with:** `agent-flow-design.md` (workflow example), `cYAAG_Campaign_Creation_End_State_Architecture.md` (target design), `docs/agentic-fundraising-mvp-review.md` (participant-side review)
- **Code basis:** `wheels-bff` @ `main` (`38063e7`), `wheels-ui` @ `dev` (`69d957e`). Read, not run.

A campaign director describes a goal to AGNI. Subagents with specific roles turn it into a reviewable campaign package. People approve it at gates, and platform services publish it.

**Approve and publish are buttons, never AGNI tools.**

## 1. Names used in this plan

The same names are used in every section.

| ID and name | Kind | Output artefact |
|---|---|---|
| **A1 Campaign Strategist** | Subagent | `StrategyProposal` |
| **A2 Mission Planner** | Subagent | `MissionPlan` |
| **A3 Mobilization Planner** | Subagent | `MobilizationPlan`, including the `RewardPlan` |
| **A4 School Enablement Planner** | Subagent | `EnablementPlan` |
| **A5 Impact Planner** | Subagent | `ImpactPlan` |
| **A6 Communications Planner** | Subagent | `CommunicationDrafts` |
| **A7 Consistency Reviewer** | Subagent | `ReviewReport` |
| **A8 Mission Coordinator** | Subagent, after launch | `ActionRecommendation` |
| **A9 Impact Analyst** | Subagent, after launch | `ImpactReportDraft` |
| AGNI | The chat the director talks to | None |
| Orchestrator, Validators, Publish service | Ordinary code, not agents | `CampaignPackage`, published records |

## 2. Workflow

### Roles

| Role in system | Exists today? | What it can do today | Use in this plan |
|---|---|---|---|
| **Platform Admin** (`ADMIN`) | Yes | Create and edit campaigns, send notifications, manage users | Approves every gate at launch |
| **Campaign Admin** (`COMMUNITY_MANAGER` plus a `CampaignAdmin` assignment) | Yes | Can be assigned to a campaign. I found no server permission that uses the assignment | Reviews their own campaign after launch, once permissions are added |
| **Section reviewer** (partnerships, program, impact, communications) | **New** | n/a | A permission on a run or campaign, not a new `UserRole`. Admin covers it at launch |
| **Mission Leader** | **New** | n/a | A per-mission assignment, needed after launch |
| **Impact Verifier** | **New** | n/a | A separate permission so the drafter is not the verifier |

### Steps

| Step | Subagent | Reads | Produces | Used next by | Human | Role in system |
|---|---|---|---|---|---|---|
| 1. Brief | AGNI | Director's words | Campaign run | A1 Campaign Strategist | Describes the goal | Platform Admin |
| 2. Strategy | A1 Campaign Strategist | Brief, approved source text | `StrategyProposal` | A2 to A7 | Answers blocking questions | Platform Admin |
| **Gate 1** | — | `StrategyProposal` | Confirmed strategy | A2 Mission Planner | Approves or revises | Platform Admin |
| 3. Missions | A2 Mission Planner | Confirmed strategy | `MissionPlan` | A3, A4, A5, A6, A7 | Waits | — |
| **Gate 2** | — | `MissionPlan` | Confirmed missions | A3, A4, A5 | Edits, approves or revises | Platform Admin |
| 4. Specialist plans (parallel) | A3 Mobilization Planner | Strategy, missions, current point rules | `MobilizationPlan` with `RewardPlan` | A6, A7 | Waits | — |
| | A4 School Enablement Planner | Strategy, missions, EduPyramids method | `EnablementPlan` | A6, A7 | Waits | — |
| | A5 Impact Planner | Strategy, missions | `ImpactPlan` | A6, A7 | Waits | — |
| 5. Communications | A6 Communications Planner | Strategy, missions, A3 segments, A5 claim definitions, A4 stages | `CommunicationDrafts` | A7 | Waits | — |
| 6. Check | Validators, then A7 Consistency Reviewer | All artefacts | `ReviewReport` | Orchestrator builds `CampaignPackage` | Waits | — |
| **Gate 3** | — | `CampaignPackage`, `ReviewReport` | Signed package version | Publish service | Resolves blockers; approves the `RewardPlan` (points and levels) as its own item; approves, revises or rejects the package | Platform Admin (later: section reviewers) |
| **Gate 4** | — | Signed version | Published records | Participants, A8, A9 | Presses Publish | Platform Admin |
| 7. After launch | A8 Mission Coordinator | Mission events | `ActionRecommendation` | Mission Leader | Decides | **New:** Mission Leader |
| | A9 Impact Analyst | Payments, evidence, `ImpactPlan` | `ImpactReportDraft` | A1 for replanning | Verifies and decides | **New:** Impact Verifier |

```mermaid
flowchart TD
    B["Brief to AGNI"] --> A1["A1 Campaign Strategist"] --> G1{"Gate 1: strategy"}
    G1 --> A2["A2 Mission Planner"] --> G2{"Gate 2: missions"}
    G2 --> A3["A3 Mobilization Planner"]
    G2 --> A4["A4 School Enablement Planner"]
    G2 --> A5["A5 Impact Planner"]
    A3 --> A6["A6 Communications Planner"]
    A4 --> A6
    A5 --> A6
    A6 --> A7["Validators and A7 Consistency Reviewer"] --> G3{"Gate 3: package"}
    G3 --> G4{"Gate 4: publish"} --> L["Live campaign"]
```

A revision reruns that subagent and everything that reads its output, and cancels approvals given after it.

## 3. What gets published: artefacts against current platform capability

| Label | Meaning |
|---|---|
| **Ready** | Publish can use it today |
| **Extend** | Table or feature exists but needs a write path, field or screen |
| **New** | Nothing suitable exists |
| **Internal** | Used for review and by other subagents; participants never see it |

### A1 Campaign Strategist → `StrategyProposal`

| Content | Published to | Status |
|---|---|---|
| Title, short and long description, type, dates, location | `Campaign`; shown on `/campaigns/:id` | **Ready** |
| Funding target | `Campaign.targetAmount` | **Extend:** no currency, and the campaign page does not show it |
| Tags | `CampaignTag`; shown on the campaign page | **Extend:** create accepts them, the form has no field |
| School and children goals | `CampaignMilestone` | **Extend:** nothing writes or displays it |
| Assumptions, unknowns, sources | Run record | **Internal** |

### A2 Mission Planner → `MissionPlan`

| Content | Published to | Status |
|---|---|---|
| Top-level mission targets | `CampaignMilestone` | **Extend** |
| Mission and task hierarchy, dependencies, owner roles | `CampaignMission`, `CampaignTask` | **New:** including participant screens |

### A3 Mobilization Planner → `MobilizationPlan`

| Content | Published to | Status |
|---|---|---|
| Individual and team donor journey | Registration and payment flow | **Extend:** works only for Mission Schools |
| Alumni group missions | Teams, invitations, `CampaignTeam` | **Ready** for people to form teams; a team has no mission target (**New**) |
| Referral activation | Referral codes, share sheet | **Ready** |
| Volunteer journey | Join and activity logging | **Ready** at a basic level |
| Points and rewards | See `RewardPlan` below | Mixed |
| Corporate sponsor, school champion, implementation partner journeys | None found for campaigns | **New** |
| Segments, pilot counts, assumptions | Run record | **Internal** |

#### `RewardPlan`: owned by A3 Mobilization Planner

**Rewards are points only.** Points unlock named rewards. A3 proposes the values and the reward levels, people approve them, and ordinary code awards them. No subagent grants points.

**Points earned**

Existing values are kept, because members already hold points under them.

| Action | Points | Platform today |
|---|---|---|
| Create an account | 50 | **Ready** |
| Join the campaign | 50 | **Ready:** `Campaign.rewardPoints`, can be set per campaign |
| Contribute one school | 500 per school | **Ready:** fixed in code |
| A person you referred registers or joins | 20, then 10, 5, 3, 2, 1 up the referral chain | **Ready:** fixed in code |
| A person you referred contributes one school | 250, then 125, 63, 32, 16, 8, 4, 2, 1 up the campaign referral chain | **Ready:** fixed in code |
| Alumni team reaches 10 schools (M1) | 500 to the team score | **New** |
| Verified volunteer activity | 50 per activity | **New:** activities are logged, not verified or awarded |
| Verified school enablement, to the school champion | 200 per school | **New:** needs evidence records |
| Sharing a link with no resulting registration | 0 | No award |

Contribution points are reversed on refund. One school gives the contributor 500 points and can give up to 501 more across the referral chain.

**Rewards that points unlock**

Levels are based on total points earned. Reaching one deducts nothing.

| Level | Points | Reward | Typical way to reach it |
|---|---|---|---|
| Supporter | 100 | Supporter badge | Create an account and join |
| Connector | 200 | Connector badge | Join and bring 5 people |
| School Champion | 500 | Digital certificate | Fund one school |
| Impact Leader | 1,500 | Name on the campaign recognition list, with consent | Fund two schools and bring others |
| Mission Leader | 5,000 | 10-school certificate and featured story, with consent | Fund or mobilize about 10 schools |
| Ambassador | 10,000 | Ambassador title and a school impact report | Sustained mobilizing |

**Platform support for the levels:** `Reward` can hold each one, and `UserReward` can record who has it, but nothing calls the award function today and I found no reward screens. **New:** the unlock rule and the screens.

**Why levels and not spending:** the existing `redeem` API subtracts from `totalPoints`, so spending would lower a member's total. It stays unused.

**Rules for A3:** propose only values the code can apply, except join points, which it may set per campaign; never award points for unverified actions; no cash, vouchers or gifts.

### A4 School Enablement Planner → `EnablementPlan`

| Content | Published to | Status |
|---|---|---|
| Delivery stages, checklist, partner needs | `CampaignTask` entries under the enablement mission | **New** |
| School list, partner assignment, readiness status | School registry | **New.** Contributions store selected school IDs, but there is no registry |
| Capacity risks | Run record | **Internal** |

At launch this artefact **publishes nothing participants can see**. It is a delivery plan for the program team.

### A5 Impact Planner → `ImpactPlan`

| Content | Published to | Status |
|---|---|---|
| Metric names, units, values | `ImpactMetric`; `GET /campaigns/:id/impact` reads it | **Extend:** nothing writes it, and no screen I checked calls the endpoint |
| Funded-school count | Contribution summary on the landing page | **Ready** for Mission Schools. It counts paid equivalents, not enabled schools |
| Evidence rules and verification steps | Evidence and verification records | **New** |
| Claim definitions | Given to A6 Communications Planner | **Internal** |

### A6 Communications Planner → `CommunicationDrafts`

| Content | Published to | Status |
|---|---|---|
| Campaign page copy | `Campaign.shortDesc`, `description` | **Ready** |
| Cover image and video | Media upload, then campaign URL fields | **Ready.** A person supplies the files |
| Invitation message | Share sheet | **Extend:** text is hard-coded in the UI |
| Email copy | SES mail and the email composer | **Extend:** admin send targets three Mission Schools segments only |
| In-app announcement | Notifications and broadcasts | **Ready.** Sent only when an admin chooses |

### A7 Consistency Reviewer → `ReviewReport`

**Internal.** It controls whether Gate 3 can be approved.

### What publishing creates, by phase

| Phase | Records created at Gate 4 |
|---|---|
| 1 | `Campaign` and `CampaignTag` |
| 2 | Plus `CampaignMilestone`, `CampaignMission`, `CampaignTask` |
| 3 | Plus join points, one `Reward` per level linked by `CampaignReward`, saved invitation and message drafts, and metric definitions. Nothing is sent or awarded at publish |
| 4 | Plus campaign configuration (price, options, currency), so it can accept contributions |

## 4. Orchestration layer

```mermaid
flowchart TB
    D["Director: AGNI chat and review workspace"] --> API["/campaign-runs API (admin only)"]
    API --> ORC["Orchestrator: state machine, gates, retries"]
    ORC --> DB[("Runs, tasks, artefacts, approvals, events")]
    ORC --> Q["Job queue"]
    Q --> W["Subagent runner: prompt, tools, output schema, limits"]
    W --> BR["Bedrock"]
    W --> ORC
    ORC --> V["Validators: schema, arithmetic, references, permissions"]
    ORC --> PUB["Publish service"]
    PUB --> CS["CampaignsService and new mission service"]
```

A director-mode AGNI gets only these tools: `start_campaign_run`, `get_run_status`, `answer_question`, `request_revision`, `show_package`.

- **Modules:** `agents` (one runner for all subagents), `campaign-runs` (orchestrator, gates, API), `missions`.
- **Tables, all additive:** `CampaignRun`, `AgentTask`, `AgentProposal`, `RunApproval`, `RunEvent`, `CampaignMission`, `CampaignTask`.
- **Run states:** `DRAFT → PLANNING → STRATEGY_REVIEW → PLANNING → MISSION_REVIEW → PLANNING → VALIDATION → AWAITING_APPROVAL → APPROVED → PUBLISHING → PUBLISHED`, plus `NEEDS_INPUT`, `REVISION_REQUIRED`, `ON_HOLD`, `REJECTED`, `FAILED`, `CANCELLED`.
- **Hosting:** AWS App Runner throttles CPU on instances with no active requests, so agent jobs should not run fire-and-forget in the API process. Proposed: SQS plus a worker that runs one subagent step per request.
- **Models:** AGNI chat stays on Claude Haiku 4.5. A Sonnet-class model for A1, A2 and A7, chosen by an evaluation set.
- **Limits:** no subagent writes campaign records, sends messages or moves money.

## 5. Worked example: Future-Ready Children

Outputs below are illustrations, not results.

**Brief (Platform Admin to AGNI):** "Help 5 million children become future-ready by enabling 10,000 schools with the EduPyramids method, at $365 per school."

### Gate 1: the director reviews the A1 Campaign Strategist output

| `StrategyProposal` on screen | Value |
|---|---|
| Goals | 10,000 schools; 5,000,000 children (500 per school average) |
| Funding target | $3,650,000 |
| Assumption | $365 per school, unconfirmed |
| Blocking questions | Who owns the campaign? Which region first? What dates? |

**Platform Admin:** answers the questions and approves. **Then used by:** A2 Mission Planner.

### Gate 2: the director reviews the A2 Mission Planner output

| Mission in `MissionPlan` | Target | Owner role |
|---|---|---|
| M1 Fund Schools: alumni 10-school fundraising | $3,650 per group | Mission Leader |
| M2 Mobilize People | 100 participants | Mission Leader |
| M3 Enable Schools (after M1) | 10 schools | Program reviewer |
| M4 Verify Impact (after M3) | Evidence for 10 schools | Impact Verifier |

**Platform Admin:** changes M2 to 50 participants and approves. **Then used by:** A3, A4 and A5, which refer to M1 to M4.

### Between Gate 2 and Gate 3: no human action

| Subagent | Produces | Consumed by |
|---|---|---|
| A3 Mobilization Planner | Alumni teams for M1; referral invitations for M2; corporate sponsor journey marked **New**; the `RewardPlan` | A6 Communications Planner uses the segments and rewards |
| A4 School Enablement Planner | Funded → readiness → partner → enabled → evidence, for M3; partner capacity unknown | A6 uses the stages; A7 checks them |
| A5 Impact Planner | "Schools funded" and "schools enabled" as separate metrics, for M4 | A6 uses the claim definitions |
| A6 Communications Planner | Page copy, invitation, email draft. Calls $3,650 "funding for 10 school equivalents" | A7 Consistency Reviewer |

### Gate 3: the director reviews the package and the A7 Consistency Reviewer output

First, the A3 Mobilization Planner `RewardPlan`, approved as its own item. The screen shows the two tables in section 3 and what they mean for this campaign:

| Example member | Points | Levels reached |
|---|---|---|
| New member who joins | 50 + 50 = 100 | Supporter |
| Member who joins and funds one school | 100 + 500 = 600 | up to School Champion |
| Alumni leader who funds one school and brings 9 colleagues who each fund one | 600 + 9 × 20 + 9 × 250 = 3,030 | up to Impact Leader |

Then the whole package. The screen shows one tab per artefact, a preview of the campaign page using the existing preview, and the issue list:

| `ReviewReport` issue | Raised against | Blocks approval? |
|---|---|---|
| Partner capacity unconfirmed | A4 `EnablementPlan` | No, recorded as a risk |
| Draft email says "10 schools enabled" | A6 `CommunicationDrafts` | **Yes** |
| Corporate sponsor journey has no platform support | A3 `MobilizationPlan` | No, excluded from publish |
| Draft invitation promises the School Champion certificate | A6 `CommunicationDrafts` | **Yes** until level unlocking is built |

**Platform Admin:** requests a revision. A6 reruns, then A7. The admin approves the new version.

### Gate 4: publish

The screen lists exactly what will be created, using the table in section 3, and what will **not** be: sponsor journey, school registry, evidence records. **Platform Admin** presses Publish.

## 6. Fix before any agent work

1. **Admin endpoints that need only a login.** In `auth.controller.ts`: `GET admin/all-users`, `GET admin/user/:id/points-breakdown`, `DELETE admin/user/:id`, `DELETE admin/event/:slug/participant/:phone`. Also `POST /rewards`.
2. **AGNI tool scope.** Every caller of `/recommendations/ask` gets `join_campaign`. Director tools must never reach that endpoint.
3. **Untyped request bodies** on campaign create and update.
4. **AGNI issues from the last review**, mainly lost referral credit on join.
5. **Redemption stays off.** The `redeem` API exists, checks points before its transaction and could be overspent by two requests at once. Close or fix it before rewards are announced.

## 7. Delivery plan

| Phase | Scope | Done when |
|---|---|---|
| **0. Safety** | Section 6 | Non-admins get 403; referral credit works through AGNI |
| **1. Draft with AGNI** | A1 Campaign Strategist pre-fills the existing Create Campaign form and preview | A director goes from brief to draft campaign and publishes manually |
| **2. Orchestrator** | Gates, queue, A2 Mission Planner, A7 Consistency Reviewer, missions | A run survives a restart; publishing twice creates one campaign |
| **3. Full team** | A3 to A6 including the `RewardPlan`, partial revision, director AGNI tools | A false "schools enabled" claim and an undeliverable reward are both blocked |
| **4. Campaign configuration** | Replace hard-coded Mission Schools price, pages and points; per-campaign point rules | A second campaign accepts contributions with no code change |
| **5. After launch** | A8 Mission Coordinator, A9 Impact Analyst, evidence records, new roles | Nothing changes state without a person |

**Every phase:** behind a feature flag, additive migrations only, per-run cost cap, manual campaign creation keeps working. `dist/` is committed, so rebuild after source changes.

## 8. Changes from the end-state design

| Design says | This plan | Why |
|---|---|---|
| A2 to A6 run in parallel | A2 first, then A3 to A5, then A6 | Later subagents need confirmed mission references |
| One approval of the package, after strategy | Adds Gate 2 for missions | Errors in missions would spread to four subagents |
| Several named approvers | Platform Admin first | Those roles do not exist yet |
| Mobilization plans segments and journeys | A3 also owns the `RewardPlan` | Rewards were not assigned to a planning agent |
| Intake reads documents | Pasted text | No document ingestion exists |
| Durable workflow engine | Postgres state plus a queue | Enough for one workflow |

## 9. Decisions needed

| # | Decision | Suggested default | Needed by |
|---|---|---|---|
| 1 | Who can start, approve and publish a run? | Platform Admin for all | Phase 1 |
| 2 | Should Campaign Admins approve anything for their campaign? | Not at launch | Phase 3 |
| 3 | Queue and worker | SQS plus Lambda | Phase 2 |
| 4 | Approved EduPyramids and policy source text | Named content owner | Phase 1 |
| 5 | Currency, with PayPal in USD and Razorpay in INR | USD goal, shown separately by currency | Phase 4 |
| 6 | Evidence standard for "school enabled" | Impact reviewer defines it | Phase 5 |
| 7 | Show missions to participants, or keep them internal at first? | Internal until phase 3 | Phase 2 |
| 8 | Confirm the point values and reward levels | As in section 3 | Phase 3 |
| 9 | Do points members already hold count toward levels? | Yes | Phase 3 |
| 10 | Does a certificate or recognition tied to donations affect tax receipts? | Ask finance before announcing | Phase 3 |
