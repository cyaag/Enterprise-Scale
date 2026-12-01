# L200 Modernization, Day 3: Speaker Notes, Slides 22-38 (Session 3.2, Workflow Design and Build)

**Source deck:** `raw/Trainingprograms/Kyndryl/L200 - Modernization-US-Nov16/Day 3/L200 Modernization - Day 3.pptx` (read only; unchanged).
**Covers:** Session 3.2, from the section divider (slide 22) to the discussion and wrap-up (slide 38). That is the due diligence and transition workflows (23-26), extensibility (27-32) and MCP (33-37).
**Format per slide:** *Say*, *Show*, *Ask or check*, *Watch for*. The deck's own speaker notes on slides 29, 30 and 32 have been reworked into the notes below.
**Timing (suggested):** about 85 minutes. Slides 22-26: 23 minutes. Slides 27-32: 26 minutes. Slides 33-37: 21 minutes. Slide 38: 15 minutes, the only per-slide time the deck states. Slide 27 also says "0.5 hrs" for its section. If you are short, compress slides 26, 35 and 37.
**Connection to the repo:** some points tie to the `consult-modernization-enablement` repository. They are marked **Repo tie-in** and are optional.
**Read first:** slides 27-32 and 38 still carry Day 2 labels, and a few facts differ between slides. See *Before you present* at the end.

---

## Due diligence and transition workflows (slides 22-26)

### Slide 22: Section divider, Session 3.2 Workflow Design and Build (Lecture)
**Say:** "In 3.1 we looked at where configuration lives. Now we use it. We look at two real workflows, due diligence and transition, then at how to extend a workflow for a client, and then at MCP, which is how workflows reach tools and data."
**Do:** Pause on the divider. Give the three-part roadmap so people know that MCP is coming.

### Slide 23: Due diligence and transition, end to end
**Say:** "Two phases, one chain. Due diligence agents study what the customer has. Transition agents take what due diligence produced and use it to move the service over. A person stands between the two."
**Show:** Follow the picture from left to right.
- **Inputs:** customer ITSM and application artifacts.
- **Due diligence (18 agents):** analyses ITSM data, knowledge base, CMDB, KEDB, SOPs, runbooks and other artifacts to validate the Kyndryl solution. Outputs include ticket analysis, SOPs, runbooks, SLAs, infrastructure and tool discovery, DevOps, integration, code analysis, data quality, maturity scoring and automation and agentic opportunities.
- **Gate:** the DD engagement team validates the DD artifacts, and the transition agents take them in as input.
- **Transition (11 agents):** produces transition plans, KT sessions, a curated knowledge base, gaps and risk registers, staff certifications, access provisioning and decommissioning, training and go-live readiness.
- **Gate:** transition, delivery and AMS leads validate the TR artifacts before transition begins.
**Key point:** The output of one phase is the input of the next. A weak DD artifact that gets approved becomes a weak transition plan.
**Say (the note at the bottom):** "Traditional AMS is quoted at 6 months. With agentic AMS the estimate is about 2 months, *after* the landing zone and all the agents are configured in the customer environment."
**Watch for:** People will remember "6 months to 2" and drop the condition. Say the condition twice. It is an estimate, and setup time sits outside it.
**Ask or check:** "Where is the human in this picture?" At both validation gates, and guiding execution and reviews throughout.

### Slide 24: The six phases of the due diligence workflow
**Say:** "Read the subtitle with me: every phase writes to the asset store, every phase has a review gate, and nothing advances on the agent's own authority."
**Show:** The six phases and the review under each: Engagement Planning, ITSM Analysis, Process Analysis, Technical Discovery, Governance and Compliance, Maturity Scoring.
**Say (under every gate):**
- **A write to the asset store.** Each phase's output lands in the Kyndryl DD Asset Store. That is what makes the next phase's inputs exist.
- **A named human owner.** The DD team or the engagement team signs the gate. "The agent produces; a person accepts."
**Key point:** Re-running a phase for gaps or anomalies is a designed path, not an exception. The slide says people will use it in the lab.
**Ask or check:** "The process analysis output has an obvious gap. Do you edit the file by hand, or re-run?" Use the re-run path with the gap addressed, then review again. A silent hand edit leaves no record of what the workflow produced.
**Watch for:** The next slide lays out Governance and Compliance before Technical Discovery. Use this slide's order unless the program team confirms otherwise.

### Slide 25: Due diligence workflow (the detailed picture)
**Say:** "This is the same six phases with the agents inside them. Do not try to read every box. Find the pattern first: inputs, agents, asset store, review, owner."
**Show:** Walk the left column top to bottom, then the right column.

| Block | Inputs | Agents shown | Review by |
|---|---|---|---|
| Engagement kick-off | Deal solution docs | Engagement planning | DD team |
| ITSM analysis | Customer ITSM data | Ticket analysis, KB analysis, SLA analysis | Engagement team |
| Process analysis | SOPs, SME sessions, interviews | SOP analysis, RunBook builder, Shadow, Reverse shadow, Interview analysis | Engagement team |
| Governance and compliance | Licenses, audit reports | Compliance, Data quality | Engagement team |
| Technical discovery | Git repos, CMDB, cloud APIs, licenses, reports | Code analysis, Infra discovery, CMDB analysis, Integration discovery, Tool discovery, DevOps assessment | Engagement team |
| Maturity | Kyndryl asset store | Maturity scoring, Agentic ROI | DD team (final review) |

**Show (legend):** Point at the bottom of the slide: Agent Builder workflows, human expert guiding execution, existing assets and tools, customer assets as input, and agent output.
**Key point:** The DD team opens and closes the workflow. The engagement team owns the reviews in the middle.
**Ask or check:** "Which block depends most on people rather than systems?" Process analysis, because it needs SME sessions and interviews. It is also the one most likely to slip on a real engagement.
**Watch for:** The boxes add up to **19** agents, but slide 23 says **18**. If someone counts, say the number is to be confirmed. Do not invent an explanation.
**Repo tie-in (optional):** the repo has folders whose names match most of these boxes: `DD18_Engagement_planning_agent_v2`, `dd01_ticket_analysis_agent_blob`, `SLA-analysis agent`, `dd-03_SOP-Extractor-Agent`, `dd-04-Runbook-Builder`, `dd05_shadow_agent`, `dd-06_reverse_shadow_agent`, `dd19_sme-interview-analysis-agent`, `Compliance Assessment Agent`, `dd-12_Data-Quality-Agent`, `dd-07_code-analysis-agent`, `infrastructure_discovery`, `CMDB Health Analysis`, `Integration Discovery Agent`, `Tools-discovery agent`, `dd-13_devops-maturity-agent`, `dd_16_maturity_scoring` and `dd-17_agent_roi_planner`. These are matched by name only. I did not check that they are the agents behind the slide, and I did not match KB analysis with confidence.

### Slide 26: Transition workflow
**Say:** "Transition starts where due diligence finished. Look at the inputs: DD artifacts."
**Show:** The three blocks.
1. **Planning and onboarding:** Planning agent, Onboarding agent, Access provisioning. Reviewed by the transition team.
2. **KT transfer:** KT co-ordination, KB articles, Staff certifications. Reviewed by the transition team.
3. **Operation readiness:** Gap remediation agent, Risk register, Parallel-operations agents, Go-live readiness, Access decommissioning. Reviewed by the engagement team.
**Key point:** Access is handled at both ends. It is provisioned for the incoming team early and decommissioned for the incumbent team at readiness. Slide 23 lists both as outputs. This is a security control a client will ask about.
**Ask or check:** "What is the risk if access decommissioning runs before go-live readiness is accepted?" The incumbent loses access while the incoming team may not be ready to take over.
**Watch for:** The 11 boxes here match the "Agents - 11" on slide 23. Some labels, such as Risk register and Access provisioning, read as outputs or tasks, so avoid debating what counts as an agent.

---

## Extensibility (slides 27-32)

### Slide 27: Section divider, Workflow Design Principles and Extensibility
**Say:** "You have seen two catalog-scale workflows. The next question every client asks is, 'Ours is different. Can you change it?' This section is how you answer."
**Do:** Say it is lecture, Q&A and discussion, and ask people to hold one real client environment in mind for the discussion at the end.
**Watch for:** The slide reads **"Day 2, Session 2.5"**. Fix the slide before delivery if you can. If you cannot, say once that it belongs to today's Session 3.2 and move on.

### Slide 28: Three extensibility options, one governance rule
**Say:** "Reuse, customize or integrate. The checkpoint discipline does not change in any of them."
**Show:** The three options.
- **Option 01, start from the Starter Catalog:** prebuilt, expert-validated workflows, ready to demo or deploy with little or no change. "Always look here first."
- **Option 02, customize in Agent Builder:** a semi-agentic environment to tailor agents, routing and tool connections for one client, keeping human-in-the-loop (HITL) checkpoints and approval gates.
- **Option 03, integrate through open standards:** MCP and A2A let a workflow plug into the client's existing tools and third-party agents instead of replacing them.
**Key point (governance bar):** HITL checkpoints sit at every critical step, for example "Verifies Report?" and "Verifies and Merges PR?". "The workflow can change. The checkpoint discipline does not."
**Ask or check:** "A client wants to remove an approval step to go faster. Which option allows that?" None of the three. It is a governance decision, not an extensibility option.

### Slide 29: Example A, the Major Incident workflow
**Say:** "Here is the scenario. An enterprise client has a major incident that disrupts the business. There are two connected flows. The first fixes this incident. The second tries to stop the next one."
**Show (Flow 1, resolution):** New issue, Service Desk, Triage Agent, L1 Support, L2 Support, Resolved. The issue is checked against the Knowledge Hub and triaged for severity. L1 application support tries a quick fix. Unresolved tickets go to L2 for review and fix. The business user and application SME validate outcomes along the way.
**Show (Flow 2, prevention):** RCA Agent, KB Article Gen, Change Manager, Planner Agent, CR Submitted. After resolution, a root-cause report and knowledge article are produced and **verified by the SRE Lead**. The Change Manager and Planner agents then produce preventive change records and scripts.
**Show (extensibility in play):** Triage, App Support and Change Manager are catalog agents, tailored to the client's own ITSM and change tooling. "A customization, not a rebuild."
**Outcomes cited:** productivity improvement across the incident lifecycle (no figure given), 70 to 80 percent higher quality root cause analysis, and less dependency on scarce SMEs.
**Key point:** The knowledge article from Flow 2 feeds the Knowledge Hub that Flow 1 checks. That loop is what makes this more than ticket automation.
**Ask or check:** "Where would you refuse to remove a human?" Expect the SRE Lead's verification and the point before any change is implemented.
**Watch for:** The slide gives no source or baseline for the percentages. Present them as outcomes the deck cites, not as a commitment to a client.
**Repo tie-in (optional):** the November 16 cohort built incident-management agents like these for a fictional client in a hackathon. Those folders have since been removed from `main`, so show them only from Git history.

### Slide 30: Example B, the SDLC acceleration workflow
**Say:** "Different problem, same shape. A client hands you a Business Requirements Document. We go from requirements to user stories, then from user stories to merged code."
**Show (Flow 1):** BRD document, Requirements Analyst, Domain Design, Pattern Recommendation, High-Level Design, User Story. Design and solution expert agents produce the domain design and requirements spec, then the high-level design, then epics and user stories. They are checked against the Knowledge Hub and **verified by the Product Owner**.
**Show (Flow 2):** Code Implementation, Unit Test, BDD Agent, Build Status, PR Submitted, PR Merged. Agents implement against coding standards and add unit tests and BDD scenarios. The Build Status Agent checks build health and, on failure, raises GitHub issues to Copilot. **Dev and QA SMEs verify** code and test cases before merge.
**Show (extensibility in play):** Development, test and build agents work with the client's existing GitHub and Copilot toolchain through MCP and A2A, not a custom connector.
**Outcomes cited:** 20 to 30 percent productivity improvement, and less dependency on developers, QA and SMEs.
**Key point:** Compare with Example A. Both have two connected flows, named human verifiers and reuse of the client's tools.
**Ask or check:** "A build fails and Copilot proposes a fix. Who decides it can merge?" The Dev or QA SME.
**Watch for:** "Less dependency on developers" can sound like a headcount claim. Frame it as less waiting on scarce people, and keep the verification step in the same sentence.
**Repo tie-in (optional):** the repo has `adai-apps-*` folders named for requirements analyst, domain design, pattern recommendation, unit test and user story, plus `high-level-design-agent`. These are matched by name only.

### Slide 31: When to customize, and when not to
**Say:** "Four situations, four paths. The reasoning matters more than the table."
**Show:** Reveal one row at a time and ask for the path before you say it.

| Situation | Recommended path | Why |
|---|---|---|
| Client environment closely matches the catalog use case | Use the standard workflow | Fastest to deploy and already expert-validated |
| Client has tools and investments that must be reused | Customize integration points only | Keep the agent logic; swap tool connections through MCP and A2A |
| Client needs a materially different process or approval chain | Customize the workflow in Agent Builder | Build on the framework and keep HITL checkpoints |
| No catalog workflow covers the use case | Build new, then publish back to the catalog | Sandbox-to-catalog path makes the work reusable |

**Key point (the line to hold):** "Customize the edges, not the core." Prefer changing a tool connection over rewriting agent logic or an approval chain. If you rewrite the approval chain, you own the governance argument with the client's risk function.
**Ask or check:** "The client uses a different ITSM tool but the same process. Which row?" The second: integration points only.
**Watch for:** Row 3 allows a different approval chain, while the line below warns against rewriting one. These fit together: row 3 is for a **material** need, and you take it knowing the governance cost.

### Slide 32: Integration points and best practices
**Say:** "Four ways in, and seven habits that keep an extended workflow supportable."
**Show (four ways in):**
- **MCP (Model Context Protocol):** connects agents to external systems and tools. The slide summarises it as capabilities: tools, resources and prompts.
- **A2A (Agent to Agent):** an open standard for working with third-party and client-built agents.
- **LLM Gateway:** a managed entry point for model choice, with no single-provider lock-in and guardrails applied once.
- **Tools Gateway:** brokers connections to client tools such as ITSM, CI/CD, ticketing and monitoring, so agents act on real systems, not simulations.
**Show (seven habits):**
1. **Reuse before you rebuild:** check the Starter Catalog first. Most needs are a customization.
2. **Customize the edges, not the core.**
3. **HITL checkpoints are non-negotiable:** verification, RCA sign-off and PR merge keep an expert approval gate.
4. **Design for reuse from day one:** build in Agent Builder with a path from sandbox to catalog.
5. **Prefer open standards:** MCP and A2A keep a workflow portable across clients and environments.
6. **Deploy to fit the client's constraints:** the deck's notes say the platform supports public cloud, private cloud, on-premises and air-gapped. Choose on security and compliance needs, not convenience.
7. **Instrument everything:** cost governance and observability on by default, not added later.
**Ask or check:** "MCP or A2A? The client wants our workflow to query their monitoring tool." MCP. "To hand a task to an agent their team built?" A2A.
**Watch for:** The MCP card says "Platform direction includes an MCP gateway", which sounds like a future item, while slides 33-37 describe the gateway as working. Confirm what is available in the cohort's environment. Check item 6 against the client's actual deployment options before you promise it.
**Transition:** "MCP came up three times. Let us open it."

---

## MCP (slides 33-37)

### Slide 33: MCP connects agents to tools, data and prompts
**Say:** "One rule explains this slide: agents talk only to the MCP Gateway. The Gateway brings together every capability from every registered server."
**Show:** The flow: AI agents (built in Agent Builder), the MCP Gateway (a single discovery endpoint), and MCP servers (each registers its capabilities).
**Say (the three cards):**
- **Aggregated catalogue:** once a server is registered, its tools, resources and prompts are visible through the Gateway.
- **Servers change, agents don't:** adding or removing a server is transparent to existing agents, because no agent calls a server directly.
- **Checked and authenticated:** capabilities from offline servers are flagged unavailable, and each server authenticates Gateway calls with its registration API key.
**Key point:** The Gateway removes point-to-point wiring between agents and servers.
**Watch for:** "Agents don't change" is about wiring. An agent with a fixed capability list (next slide) will not pick up new tools, and it will miss one that is removed. Also keep the MCP Gateway separate from the LiteLLM model gateway from slide 7.
**Repo tie-in (optional):** in the agent template, the client calls the gateway under `/api/v1/agent/` (for example `tools/list` and `tools/call`) with `MCP_AGENT_API_KEY` in an `X-API-Key` header. Model calls use a separate LiteLLM address and key.

### Slide 34: Two modes, hand-pick capabilities or discover them at runtime
**Say:** "You choose how much an agent can see. Fix the list when you create it, or let it ask the Gateway for the live list."
**Show (Static Selection):** you pick tools, resources and prompts in the MCP Capabilities Selector when you create the agent, and only those reach it at run time.
- Three tabs (Tools, Resources, Prompts), grouped by server.
- Select one row, a whole server, or Select All Online.
- Offline servers are dimmed and cannot be selected.
- Lower token overhead and fewer choices for the model.
**Show (Dynamic MCP Mode):** nothing is selected up front. The slide says the agent queries the Gateway **at every invocation**.
- Returns every capability from all online servers.
- Servers registered later appear on the next invocation.
- Offline servers drop out and come back.
- No agent update needed as the platform grows.
**Show (choosing):** Dynamic for orchestrators and general-purpose assistants. Static for focused agents with a known toolset. If a capability is missing, check the server is online and registered, click Refresh, or switch to Dynamic. To change mode, edit or recreate the agent.
**Key point:** Dynamic mode widens what an agent can do without anyone reviewing the agent again. For a client, ask who is allowed to register a server, because that now changes agent behaviour.
**Ask or check:** "A payment-incident triage agent needs two read-only tools. Which mode?" Static: least privilege and predictable behaviour.
**Watch for (verify before class):** in the template copy I read (`kishore-summarization-agent`), MCP capabilities are loaded in `create_agent()`, which runs **once when the agent starts**. I did not find a reload for each request. If your instance behaves the same way, a newly registered server would appear only after a restart. Test it, or ask the platform team, before you demonstrate "appears on the next invocation".
**Repo tie-in (optional):** `MCP_DYNAMIC_MODE` switches the mode and `MCP_TOOL_METADATA` holds the static tool list. Defaults differ between files (`agent.py` in that copy defaults to dynamic, the helper in `mcp_integration.py` to static), so check the actual setting rather than assuming.

### Slide 35: Every MCP server exposes three kinds of capability
**Say:** "Tools do things, resources are read, prompts are reused."
**Show:**

| Capability | What it is | Described by |
|---|---|---|
| **Tools** | Functions the agent can invoke to do something: query a database, call an API, run a calculation. The slide says Python functions | Name, description, typed parameters |
| **Resources** | Static or dynamic data an agent reads, such as a config file or a live API endpoint | URI and MIME type |
| **Prompts** | Reusable templates stored on the server, filled in by variable substitution | `{{variable}}` placeholders |

**Show (server health):** **Online:** registered and answering health checks, fully available. **Offline:** visible but greyed out, cannot be selected or invoked. **Unknown:** metadata exists but the health check is not complete; treat as unavailable.
**Key point:** A tool's description is how the model decides when to use it. A vague description leads to wrong or missed calls.
**Ask or check:** "Tool, resource or prompt? A standard RCA report wording with the incident number filled in." Prompt. "The current CMDB export." Resource. "Create a change ticket." Tool.
**Watch for:** "Python functions" reflects the servers built on this platform. MCP itself is not tied to Python, so say so if asked.

### Slide 36: MCP Server Builder, four steps to a deployable server
**Say:** "A no-code wizard generates the server for you: FastAPI, JSON-RPC 2.0, bearer-token authentication and a container setup."
**Show:**
1. **Server details:** name, description, version, port (default 8100), category and discovery tags. Name and description are required to continue.
2. **Tools builder:** for each function, a display name, a `snake_case` function name, typed parameters and a return type. AI can generate the Python body.
3. **Resources and prompts (optional):** data sources by URI and MIME type, and prompt templates with `{{variable}}` placeholders.
4. **Review and deploy:** generate the code, preview every file, download the ZIP or register with the Gateway.
**Show (what you get):** `server.py`, `requirements.txt`, `Dockerfile`, `docker-compose.yml`, `.env.example` and `README.md`. Run it with `python server.py` or `docker compose up --build`.
**Key point:** "No-code" describes how you generate the server, not whether you can skip reviewing it. Read the generated code, especially any AI-written function body, before it can reach a client system.
**Ask or check:** "What would you check in an AI-generated tool body?" Input validation, error handling, secrets in code, and whether it changes data when it should only read.
**Watch for:** If you demonstrate this live, build one read-only tool. Check that port 8100 is free.

### Slide 37: Register with the Gateway, then run the server
**Say:** "Registration issues the key the Gateway uses to reach your server. Nothing is discoverable until the server is both registered and running."
**Show (register):** (1) Click **Register with Gateway** after generating the code. (2) Enter the server URL, Gateway URL and admin credentials. (3) The Gateway returns a unique `MCP_REGISTRATION_API_KEY`. (4) Add it to `.env` before you start the server.
**Show (run and confirm):** (1) Extract the ZIP and copy `.env.example` to `.env`. (2) Run `pip install -r requirements.txt` and `python server.py`, or `docker compose up --build`. (3) Check health with `curl http://localhost:<port>/health`. (4) The server advertises its capabilities and agents can discover it.
**Key point:** The registration key is **shown once**, so copy it immediately. The slide also says the password is never stored beyond the session.
**Say (tie back to slides 20-21):** "This `.env` now holds a secret. Never commit it. If it must travel with the code, encrypt it the way we did in 3.1."
**Ask or check:** "Your server passes the health check on your laptop, but no agent can see it. What do you check?" Whether it is registered, whether the key is in `.env`, and whether the Gateway can reach the URL you entered. A `localhost` address on your laptop is not reachable from a gateway running somewhere else.
**Watch for:** Mixing up two keys. `MCP_REGISTRATION_API_KEY` is for the server, to authenticate Gateway calls. The agent template uses `MCP_AGENT_API_KEY` to call the Gateway. Also keep real admin credentials off the projected screen.

---

## Discussion and wrap-up (slide 38)

### Slide 38: Discussion, wrap-up and bridge (15 minutes)
**Say:** "Fifteen minutes. Four questions. Bring a client environment you know, without naming anything confidential."
**Do:** Take one question at a time, about 3 minutes each, then use the last 3 minutes for the checklist. Ask for a different voice on each question.

| Question | Listen for | If the room is quiet, ask |
|---|---|---|
| Where would you draw the line between customizing and building new? | Fit of process and approval chain, not just fit of tools | "What if only the ITSM tool differs?" |
| Which engagement has tooling that needs MCP or A2A, not direct catalog reuse? | MCP for tools and data; A2A for other agents | "Is it a tool you call or an agent you hand work to?" |
| Where do HITL checkpoints add most value, and where could they safely be reduced? | Risk, reversibility and who is accountable; changes to production keep a gate | "What happens if the agent is wrong at this step?" |
| You found a gap in the Starter Catalog. How do you get a workflow built and published back? | Build in Agent Builder, sandbox, review and approval, publish to catalog | "Who has to approve it before others can use it?" |

**Watch for:** On question 3, people may suggest removing gates because agents are usually right. Keep slide 28 in view: any reduction is a governance decision with the client, and the deck calls checkpoints at critical steps non-negotiable.
**Show (wrap-up checklist):** extensibility overview delivered; both workflow examples walked through; customize-versus-standard guidance covered; every attendee engaged on at least one question; every parking-lot item has an owner and a date.
**Transition:** "That is workflow design and extensibility. Next is Session 3.3, where we design and build an agent to catalog standard."
**Watch for:** The slide says **"Bridge to Session 2.6"** and **"closes the content for Day 2"**. Do not read these out. Use the transition above, which matches slide 39.

---

## Before you present

- **Day 2 labels to fix:** slide 27 says "Day 2, Session 2.5". Slide 38 says "Bridge to Session 2.6" and "closes the content for Day 2".
- **Agent count:** slide 23 says 18 due diligence agents, but slide 25 shows 19 agent boxes. Slide 26 shows 11, which matches slide 23.
- **Phase order:** slide 24 puts Technical Discovery before Governance and Compliance. Slide 25's layout reads the other way if you go down each column.
- **Asset store names:** slide 24 says every phase writes to the Kyndryl DD Asset Store. Slide 25 labels some stores "Kyn. asset store" and others "Kyn. DD asset store". Confirm whether they are the same store.
- **MCP gateway status:** slide 32 calls it platform direction; slides 33-37 describe it as working.
- **Dynamic MCP Mode:** test "queries at every invocation" (slide 34). The template copy I read loads capabilities once at startup.
- **Claims to treat with care:** 6 months to about 2 (slide 23, conditional), 70-80 percent better RCA (slide 29) and 20-30 percent productivity (slide 30). The slides show no source or baseline.
- **Lab and build exercise:** slide 24 refers to using re-runs "in the lab", and the slides 39-46 notes assume people built a workflow in 3.2. Slides 22-38 contain no lab instructions, so confirm where the hands-on exercise comes from and add its time to the 85 minutes.
- **Diagrams:** the notes for slides 23, 25 and 26 were rebuilt from the text and shape positions in the file, not from a rendered view. Check arrows and legend colours against the slides.
- **Unsaved edits:** the deck appeared to be open when these notes were written, so they reflect the last saved version.
- **Repo tie-ins:** these come from a read-only review of the repo. Remove them if you do not want to refer to it in class.
