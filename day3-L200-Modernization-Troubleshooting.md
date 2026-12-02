# L200 Modernization, Day 3: Speaker Notes, Slides 49-63 (Session 3.4, Advanced Troubleshooting and Edge Cases)

**Source deck:** `raw/Trainingprograms/Kyndryl/L200 - Modernization-US-Nov16/Day 3/L200 Modernization - Day 3.pptx` (read only; unchanged).
**Covers:** the lecture of Session 3.4, from the objectives (slide 49) to the build-time failures table (slide 63). Slide 48 is the section divider and slide 64 starts Lab Exercise 3.2, so neither is covered here. Slides 49-63 are text slides, so these notes follow the slide text and the deck has no speaker notes of its own for them.
**Format per slide:** *Say*, *Show*, *Ask or check*, *Watch for*. **Timing (suggested):** about 50-60 minutes for the fifteen slides. Give most of the time to slide 50 (the method), slides 53-59 (the six scenarios, about 5 minutes each) and slide 60 (escalation rules). Slides 51-52 and 62-63 are quick.
**Slides with screenshots:** slides 51, 53, 54, 57, 58 and 59 end with a "What you see" area that appears to hold a screenshot. I read the slide text only, not the images, so check them before class and add what they show.
**Connection to the repo:** a few points tie to the `consult-modernization-enablement` repository. They are marked **Repo tie-in** and are optional.

---

### Slide 49: Session 3.4 objectives
**Say:** "By the end of this session you can fix, route and write up a failure. The bar is 70 percent or better on the scenario diagnoses."
**Show:** The four outcomes.
- **Troubleshoot common issues:** one repeatable method for every failure category, not a different trick per symptom.
- **Handle edge cases:** the six ways these workflows actually fail, worked through in groups on real error text.
- **Know the escalation paths:** what to escalate immediately, what to self-resolve first, and what an escalation must contain.
- **Document what you found:** execution ID, failing node, root cause category and fix, so the next person can search for it.
**Key point:** The 70 percent bar is on diagnoses. A right fix with the wrong category does not count, and slide 50 explains why.
**Watch for:** The slide does not say how the 70 percent is measured. Decide before class whether it is the Lab Exercise 3.2 score, and tell people.

### Slide 50: The method, five steps every time
**Say:** "Same five steps in the workshop and on the job. The category you land on decides who fixes it."
**Show:** Walk the five boxes.
1. **Observe:** capture the exact symptom before touching anything: execution status, flagged node, literal error text, timestamp. Screenshots and exact wording beat a paraphrase.
2. **Isolate:** find the single step where it broke. Trace the DAG left to right. A node outlined orange or red, or an output panel with an Error block, marks the failure point. Everything upstream succeeded.
3. **Diagnose:** classify into one of the recurring categories: bad or missing input, LLM or API failure, broken hand-off between steps, or network and connectivity including VPN.
4. **Resolve or escalate:** fix it if it is in your access and the runbook covers it. If it touches credentials, infrastructure or platform code, or repeats after one clean retry, escalate. "Do not keep guessing."
5. **Document:** execution ID, failing node, root cause category, fix or ticket number.
**Key point (bottom banner):** "Step 3 is the load-bearing one. A wrong category sends a correct diagnosis to the wrong queue."
**Ask or check:** "Which step do people skip under pressure?" Expect Observe (jumping to a fix) and Document.
**Watch for:** The slide says an orange or red outline marks the failure. Slide 52 says an orange border can just mean the node is selected. Say this out loud now so nobody is surprised: the outline is a hint and the detail panel is the proof.

### Slide 51: Reading a failed execution (screen)
**Say:** "Before the table on the next slide, find these three areas on a real screen."
**Show:** The Execution History screenshot. Point to the status badge (top left), the DAG in the middle and the detail panel at the bottom. The slide has a title and an image, with no other text.
**Do:** If you have a sandbox open, show a failed run live for one minute. It lands better than the screenshot.

### Slide 52: Reading a failed execution (three zones and a trap in each)
**Say:** "Each of the three zones has a trap, and they are the reason people misread failures."
**Show:** Walk the table (zone, what it tells you, the trap).
- **Status badge, top left:** run finished, failed or in progress. **Trap:** it can read Completed even when a step returned an error. "Never trust the badge alone."
- **The DAG:** each box is one agent step. Blue dot on the left is input, green dot on the right is output, so you can see what data moved between steps. **Trap:** an orange border means the node is selected or expanded, not necessarily failed.
- **Bottom detail panel:** opens when you click a node. The real error text lives here, often with the expected input and output shape. **Trap:** it is closed by default, so most people never look.
**Show (status colours):** Pending grey, Running blue, Waiting approval amber, Completed green, Failed red, Skipped light grey.
**Key point:** "Amber is the one to remember this afternoon. Waiting Approval is not a failure, and Scenario 6 exists because people treat it as one."
**Ask or check:** "A run shows green Completed but the customer has an empty report. Where do you look?" The detail panel on each node, starting with the last step.
**Watch for:** The status colours come from the Day 2 operations guide. If a learner missed Day 2, give them a minute here.

### Slide 53: Scenario 1, template and data structure mismatch
**Say:** "The run says Completed and the report step has an Error block. This is a hand-off problem, not an LLM problem."
**Show:**
- **Setup:** a four-step workflow: Infrastructure-input, `dd08_infrastructure_discovery_agent`, Infrastructure-markdown-report (a `json_to_markdown_agent`), Infrastructure-report. Execution shows Completed. The markdown step's output panel says it found the template but could not find DD or TR agent output data, expected a dict with keys like `_metadata`, `engagement`, `schedule`, `risk_register`.
- **Diagnostic questions:** what shape is the discovery agent's output (dict, list, raw string or null)? Does it contain the keys the template expects, with exact case and spelling? Was the template wired to the right upstream node? Did the upstream step finish, or return a partial result that still counted as completed?
- **Likely root cause:** a contract mismatch between two steps. The producer's schema changed or was never aligned with the template, and the consumer has no fallback.
- **Resolution:** re-run the discovery step alone and compare its raw output with the schema in the error. If field names differ, fix the mapping in the workflow with a rename or transform step, **not the template**, because templates are shared across many workflows. If the agent's prompt caused the drift, flag it to the workflow owner and do not patch it in a live run.
**Ask or check:** "Why is the fix in the workflow and not the template?" Because many other workflows use the same template.
**Watch for:** People will edit the template because it is the step showing the error. The failing step is not always the broken one: the error appears downstream of the cause.
**Repo tie-in (optional):** this is the same setup as the repo's `ams-json-to-markdown-agent`, which turns DD agent JSON into Markdown using blob templates. I have not checked that its expected keys match the slide.

### Slide 54: Scenario 2, input not received or in the wrong format
**Say:** "The file was uploaded, the trainee is sure of it, and the step says total files zero."
**Show:**
- **Setup:** a file-processing step such as Infrastructure-input "Parse Assessment Files" should output file metadata, parsed content, total content length and total files. It fails at once, or completes with `total files: 0` and empty content.
- **Diagnostic questions:** was a file attached to this execution (check the original input payload, not only the node)? Does the extension and format match what the parser supports? Is the file empty, corrupted or password protected? Does the step expect one file but get a batch, or the reverse?
- **Likely root cause:** an input validation gap. The step does not tell "no file", "wrong format" and "empty file" apart, so all three give the same downstream symptom.
- **Resolution:** re-trigger with a known-good sample first, to confirm the step is healthy. If the format is unsupported, tell the requester the supported formats, in a specific, non-technical message. Log the missing validation as a platform gap: invalid input should fail loudly, not produce a quietly empty result.
**Key point:** The known-good sample is the cheapest test. It splits "my file" from "the step" in one run.
**Ask or check:** "Which of the three causes is the easiest to check first?" Whether a file was attached at all.

### Slide 55: Scenario 3, the LLM call fails
**Say:** "Identify the category before you do anything else. The fix is completely different."
**Show:** The two-column table.
- **401 / 403 / invalid API key.** Cause: key missing, expired or wrong scope. Pattern: consistent, every run fails, which points to config. First check: was a key recently rotated, or did a new workflow never get valid credentials for this model? Fix: rotate or verify the key in the model connector config, confirm its scope for this model, re-run.
- **429 / rate limit / quota exceeded.** Cause: rate limit or quota on this key or the shared tenant. Pattern: intermittent, only under load, which points to capacity. First check: is one workflow retrying too hard, or is tenant usage near a shared quota? Check the Token Usage Report first. Fix: confirm backoff and retry are enabled on the step. If genuinely at capacity, this is "a quota conversation, not a retry-harder problem".
**Key point:** Consistent means config, intermittent means capacity. That pattern is the quickest way to sort the two.
**Ask or check:** "Every run fails since this morning with a 401. Retry?" No. A bad credential will not fix itself, and it is an escalate-immediately case (slide 60).
**Repo tie-in (optional):** in this repo's template, agents reach the model through the LiteLLM proxy with a key set in the deployment, so a rejected key shows up in the agent logs and the LiteLLM logs. I have not seen the deployed config, so confirm where learners should look.

### Slide 56: Scenario 3 continued, the message you show
**Say:** "This is the one category where the wording is part of the resolution."
**Show:** The sample message in the quote box: the step couldn't complete because the AI service didn't accept the request (authentication or rate-limit issue on our side, not the user's), the execution ID `exec_XXXX` has been logged, retry in a few minutes or contact support with the ID.
Three tests the message passes:
- **Specific enough to be actionable:** what failed, whose problem it is, what to do next. A user can act without knowing what a 429 is.
- **Safe enough to share:** no provider name, endpoint or key fragment. It can be read out in a client demo.
- **Traceable:** it carries the execution ID, which makes the follow-up searchable and the escalation acceptable.
**Show (resolution recap):** credentials: rotate or verify in the connector config, confirm the key covers the model, re-run. Rate limit: check exponential backoff and retry, escalate if genuinely at capacity. Always log the execution ID with the fix.
**Do (2 minutes):** Give a raw error such as a provider's 429 body and have pairs rewrite it to meet all three tests.
**Watch for:** Rewrites that still name the provider, or that leave out the execution ID.

### Slide 57: Scenario 4, error handling in post-processing
**Say:** "The LLM call worked. The workflow broke on what it did with the answer."
**Show:**
- **Setup:** the agent step succeeds, but the workflow fails parsing or transforming the response. Errors like "unexpected token" or "could not parse JSON from response", or a downstream step failing on a null or undefined field while the upstream step shows success.
- **Diagnostic questions:** look at the raw LLM output before any parsing: is it wrapped in code fences or prose, or truncated? Is `finish_reason` equal to `length` (max-token limit hit mid-answer)? Is the JSON valid but with different field names? Is it reproducible every run or only for some inputs?
- **Likely root cause:** the post-processing assumes a rigid shape, but LLM output is not perfectly deterministic. Extra prose, markdown fences or small field-name drift break a strict parser.
- **Resolution:** make parsing defensive: strip code fences before parsing and validate against the expected schema before passing it on. Fail with a clear message instead of passing a partial object. If truncation is the cause, raise the step's max-token limit or shorten the prompt and expected output. Record the exact malformed response, redacted.
**Key point:** Look at the raw output first. The parser's error message describes the symptom and the raw text shows the cause.
**Ask or check:** "What does `finish_reason: length` tell you?" The model was cut off by the token limit, so the JSON may be incomplete.
**Repo tie-in (optional):** in the repo's `adk_base` template agents, max tokens are not controlled by the `LLM_MAX_TOKENS` setting in the configmap (I checked the code on `origin/main`; that setting does not reach the model call). So raising the limit for such an agent means a code change, not an environment change. Confirm this with the program team before presenting it as a rule.

### Slide 58: Scenario 5, the LLM call fails only over VPN
**Say:** "It works on the corporate network and fails for one user on a VPN. The error is not auth and not a rate limit."
**Show:**
- **Setup:** a workflow that runs cleanly on the corporate network fails for a user on a client VPN, personal VPN or split-tunnel setup. Symptoms: connection timeout, SSL or TLS handshake failure, or a generic network error on the LLM call step.
- **Diagnostic questions:** does it happen only on this network path (test off VPN or on a different profile)? Is the VPN doing TLS inspection and re-signing certificates? Is the provider endpoint on the firewall allow-list, or does split-tunnel routing send model traffic through different rules? Is this a client or air-gapped deployment that needs a private path not yet configured?
- **Likely root cause:** a network path problem, not a platform or model problem: TLS interception, a blocked destination or split-tunnel routing through an unexpected egress.
- **Resolution:** not fixed inside the workflow. Confirm the symptom, capture the exact error and VPN profile, and escalate to network and infrastructure. If it recurs in a client environment, it belongs in the client's allow-list or firewall exception request. Do not keep retrying.
**Key point:** "A network path issue will not self-resolve by re-running."
**Ask or check:** "What is the first test to run?" Run the same step off VPN. If it passes, it is the network.

### Slide 59: Scenario 6, workflow stuck, no error, no progress
**Say:** "Nothing is red, nothing is moving. The first question is whether it is waiting on a person."
**Show:**
- **Setup:** an execution shows Running well past its typical duration. The slide gives about two to three minutes per step as the comparison. No error banner, no flagged node, no change in Execution History.
- **Diagnostic questions:** which node is it on, and is it a human-in-the-loop approval checkpoint by design? Is the step long-running by nature (large file, big model, long context)? Are other executions stuck too (isolated points to that run's input, widespread to the platform or capacity)? Has anyone asked the approver, or are they unaware?
- **Likely root cause:** an unnoticed approval gate waiting on a person, or a step hung on an unresponsive downstream call with no timeout set.
- **Resolution:** check for a pending approval first, because it is often working as designed. If truly hung with no timeout, that is a platform gap: escalate and do not cancel and re-run repeatedly without logging it. If isolated, check that run's input for something unusually large or complex.
**Key point:** Link back to slide 52: Waiting Approval is amber and is not a failure. Whether it shows as amber or as plain Running depends on the platform, so check what your sandbox shows.
**Ask or check:** "Who do you contact first for a stuck run?" The approver, before the platform team.
**Watch for:** Repeated cancel and re-run. Each one removes the evidence.

### Slide 60: Escalate immediately vs. self-resolve first
**Say:** "Getting this wrong in either direction costs time. Escalating everything is as unhelpful as escalating nothing."
**Show:** The two columns.
- **Escalate immediately, do not self-resolve:** anything involving credentials, API keys or access permissions; any suspected exposure of client data, PII or secrets in a log, error or output; network path issues in a client environment (VPN, firewall, air-gapped); the same execution failing identically after one clean retry with no config change.
- **Self-resolve first, then escalate if blocked:** input format and validation (Scenario 2), confirm with a known-good sample; post-processing parsing errors (Scenario 4), capture the raw response first; a stuck run waiting on approval (Scenario 6), check for an approver; anything the runbook covers and your access permits.
**Key point (credentials box):** "Rotate or verify through the proper channel. Never share a key, never hardcode one to 'just get it working', and never paste one into a chat to unblock a demo. A workflow that runs because someone bypassed key management is a finding, not a fix."
**Ask or check:** "A demo is in ten minutes and the key is rejected. A colleague offers theirs in chat. Do you use it?" No. Escalate and show the demo from a working sandbox instead.
**Watch for:** The slides place Scenario 1 (contract mismatch) and Scenario 3's rate-limit case in neither column. Say where they fall: Scenario 1 is a workflow-owner fix, and a genuine quota limit is an escalation.
**Repo tie-in:** the repo keeps secrets in encrypted files and in deployment secrets, not in code. Show that as the "proper channel" if learners ask what it looks like.

### Slide 61: Escalation Q&A
**Say:** "Six questions, and the first one is the one that gets escalations bounced."
**Show:**
- **What do I include?** Execution ID, exact node, exact error text, what you tried, and your root-cause category. "An escalation without an execution ID will bounce back for more information every time."
- **Who do I escalate to?** Platform, credential and infrastructure issues go to the Agent Builder platform team. Workflow logic and prompt issues go to the workflow owner. Client network issues go to the client's infra contact, through your delivery lead.
- **What if I am not sure which category it is?** Escalate as undiagnosed with everything from the Observe step. "Still faster than a wrong guess bouncing back from the wrong queue."
- **Is a client-facing failure different?** Flag it as client-facing so it is prioritised, but the content is the same. Never explain it with the raw internal error.
- **How long before escalating?** One clean, deliberate retry after addressing your best hypothesis. Repeated retries without a hypothesis obscure the original error.
- **What if it only reproduces intermittently?** Still escalate, say so, and include every execution ID. Intermittent issues are diagnosed from patterns across runs.
**Do (3 minutes):** Have each pair write a four-line escalation for Scenario 3 using the first answer. Check that every one has an execution ID.
**Watch for:** The slide does not give contact channels (queue names, email, chat). Fill these in for your cohort before class.

### Slide 62: Quick reference, trigger, what to do, what not to do
**Say:** "This is the handout. The right-hand column is the half people skip and the half that causes repeat incidents."
**Show:** The table (four triggers).
- **Input not received or wrong format:** confirm the payload included a file, validate the format, re-test with a known-good sample, state the exact supported formats. **Not:** let the step proceed with empty input, because it resurfaces three steps later.
- **LLM call fails (auth, rate limit):** identify 401 or 403 versus 429 first, verify or rotate credentials or check quota in the Token Usage Report, show a plain-language message with the execution ID. **Not:** show the raw provider error to a user or in a client demo, and do not blind-retry a 401.
- **Error in post-processing:** inspect raw output first, strip fences, validate against the schema, fail clearly if it does not match. **Not:** let a partial or null-field object continue.
- **LLM call fails only over VPN:** reproduce off VPN, check TLS interception and allow-listing, escalate to network and infra with the VPN profile noted. **Not:** treat it as a platform or model bug and start changing workflow config.
**Key point (bottom note):** "Read the What NOT to do column out loud in the debrief."
**Watch for:** The table covers four triggers, but the session has six scenarios. Scenarios 1 (template mismatch) and 6 (stuck run) are not in the handout. Add rows for them if you hand it out. Slide 62 says it should be a participant handout, so confirm someone is producing it.

### Slide 63: One more class of failure, build-time not run-time
**Say:** "So far every failure had an execution to read. These stop you before you get one."
**Show:** The table (issue, solution).
- **Cannot drag nodes onto the canvas:** open the Workflow Palette and drag from a valid activity.
- **Workflow will not save:** check every required field: name, category, sub-category, project. The name cannot contain spaces.
- **Execution fails immediately:** check all required inputs are provided. Required fields have a red asterisk.
- **Node shows Failed status:** click the node for error details. Check agent availability and input data format.
- **Cannot connect two nodes:** connect an output handle on the right to an input handle on the left, not the reverse.
**Key point (bottom box):** "None of them produce an execution, so none can be triaged with Tree A. If a participant cannot get a run to start, the five-step method has nothing to observe."
**Watch for:** "Tree A" is not defined on any slide in 49-63. It looks like a reference to a decision tree in the handbook or an earlier version of the deck. Either point learners to the right document or say "the five-step method" instead.
**Watch for:** The row "Node shows Failed status" does produce an execution, so it overlaps with the run-time scenarios. Treat it as the build-time view of the same thing.
**Ask or check:** "Which of these five will you hit first in the exercise?" Probably the name with spaces.
**Transition:** "Now you apply the method on a published workflow." Move to slide 64 (Lab Exercise 3.2), which is not covered in these notes.

---

## Before you present

- **Slide 50 vs. slide 52:** the method says an orange or red node marks the failure, and the table says orange can be only a selected node. Tell learners the detail panel is the proof.
- **Slide 62 covers four of six scenarios**, and **slide 63 mentions "Tree A"**, which is not defined in these slides.
- **No lab instructions or answer key** are in slides 49-63. The scenarios are written to be worked in groups on real error text, so decide who holds the answers and how the 70 percent is scored.
- **Screenshots** on slides 51, 53, 54, 57, 58 and 59 were not read. Check what they show.
- **Spelling:** these slides mix US ("prioritized") and British spellings in places. Notes follow the slide text where quoted.
- **Timings** are suggestions; the deck has no timing for these slides.
- **Repo tie-ins** reflect a read-only review of the repo, and the model and token-limit points are from code only, not from a running agent. Remove them if you do not want to refer to the repo in class.
