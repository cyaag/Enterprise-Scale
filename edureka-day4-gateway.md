# Module 4 – Trust Gateway: 15-minute speaker notes

Audience: participants who have seen MCP, A2A and the ACP agent. Demo code: `Module4-Demo_v1.0/demo1-acp-anp-trust/gateway.py`, `identity.py`, `trust_policy.json`.

**Timing plan**

| Min | Section |
|---|---|
| 0–2 | 1. The problem: why a gateway |
| 2–4 | 2. What the gateway is (and is not) |
| 4–8 | 3. DID-based authentication |
| 8–11 | 4. Authorization and trust levels |
| 11–13 | 5. "Negotiation": how the agent and the gateway agree on what happens |
| 13–15 | 6. What the demo shows, limits, close |

---

## 1. Why a gateway (0–2 min)

**Say:**
- So far our agents trusted whoever called them. Inside one team that is fine. Between organizations it is not.
- Once agents call other agents across company boundaries, three questions appear, and the protocol on the wire (MCP, A2A, ACP) does not answer them for you:
  1. **Who is calling?** (identity)
  2. **Are they allowed to do this?** (authorization)
  3. **Can we prove afterwards what happened?** (audit)
- If every agent implements these itself, you get 20 slightly different, slightly wrong versions. One checkpoint in front of the agents does it once.
- Same idea as an API gateway or a corporate firewall, but the caller is an agent, not a person, so there is no password prompt and no login page.

**Say (analogy):** A building reception desk. You show ID (identity), the desk checks your name against the visitor list and your floor access (authorization), and writes you in the visitor book (audit). The people on the floors do not each check ID.

---

## 2. What the gateway is (2–4 min)

**Show the diagram:**

```
 Agent (alice)  ──signed request──►  Trust Gateway :8000  ──ACP──►  ACP agent :8001
 Agent (bob)                          1 identity                      qa_agent
 Agent (mallory)                      2 replay                        summary_agent
                                      3 trust / policy
                                      4 forward
                                      audit log (every decision)
```

**Say:**
- The gateway is one endpoint: `POST /v1/invoke`. Callers never talk to the ACP agent directly.
- Four checks in a fixed order, and it **fails closed**: the first failed check stops the request, and the agent behind it is never called.
- The ACP agent stays simple. It knows nothing about DIDs or policy. That is the point: security lives in one place.
- It is about 100 lines of Python. Nothing here is magic.

**Be honest about scope:** this is a teaching gateway. A production one adds TLS, rate limits, real DID resolution over HTTPS, key rotation. I will say what is simplified at the end.

---

## 3. DID-based authentication (4–8 min)

This is the core of the talk. Take your time.

**Say:**
- A **DID** (decentralized identifier) is an identity the agent owns, not one a central login server hands out. Ours look like `did:wba:org-a.example:agents:alice`. Read it left to right: method `wba` (web-based agent), the organization's domain, then the agent's name.
- Each DID resolves to a **DID document**. It holds the agent's **public key**. In the demo the documents live in the `registry/` folder; in real ANP the agent publishes it at the organization's domain, so the domain itself vouches for the agent.
- The agent keeps the **private key** (`keys/alice.pem`) and never sends it. Ed25519 is the signature scheme.

**Walk through one request** (this is what `sign_request` and `verify_envelope` do):

1. Alice builds a payload: `did`, `skill`, `text`, `timestamp`, `nonce`.
2. She signs it with her private key.
3. The gateway reads the DID from the request and **resolves it** to the DID document, getting the public key.
4. It verifies the signature with that public key. If the signature matches, only the holder of the private key could have sent this, and nobody changed the payload on the way.

**Three small details worth saying out loud:**
- **Canonical JSON** (sorted keys, no spaces): both sides must sign and verify the exact same bytes. Otherwise a harmless reordering breaks verification.
- **Timestamp, 300-second window**: a captured request becomes useless after five minutes.
- **Nonce**: a random one-time value. The gateway remembers nonces inside the window, so replaying the same request inside five minutes gives `401 replay`. Timestamp stops old replays, nonce stops fresh ones.

**Say:** This replaces "API key in a header". An API key is a secret that anyone who copies it can reuse. Here the secret never leaves the agent, and every request is individually signed.

**Failure cases you will see in the demo:**

| Case | Result |
|---|---|
| Mallory's DID is not published | `401 unknown_did` |
| Message changed after signing | `401 bad_signature` |
| Old timestamp | `401 stale` |
| Same request sent twice | `401 replay` |

**Land this point:** authentication answers "who", not "what are they allowed to do". A perfectly valid signature from a stranger is still a stranger. That is the next section.

---

## 4. Authorization and trust levels (8–11 min)

**Say:**
- After identity is proven, the gateway asks: what is this agent allowed to do? The answer comes from `trust_policy.json`, which is plain JSON, not code.

**Show the policy:**

```json
"levels": {
  "internal": { "allowed_skills": ["ask", "summarize"], "max_input_chars": 2000 },
  "partner":  { "allowed_skills": ["ask"],              "max_input_chars": 500 }
},
"agents":          { "did:wba:org-a.example:agents:alice": { "level": "internal" },
                     "did:wba:org-b.example:agents:bob":   { "level": "partner" } },
"trusted_domains": { "org-a.example": "internal", "org-b.example": "partner" },
"denylist": []
```

**Say:**
- Two **trust levels**. Internal gets both skills and long inputs. Partner gets only `ask` and short inputs. This is least privilege: a partner agent gets what the business relationship justifies, nothing more.
- The level is found in this order (`trust_level()` in `gateway.py`): **denylist first**, then an **explicit entry** for that DID, then the **trust of the agent's home domain**.
- The domain rule is **federation**. Dave is not listed anywhere, but his DID is under `org-b.example`, so he inherits partner. The security team trusts a company once and does not enrol every new agent that company builds.
- The **denylist wins over everything**: even a valid signature from a trusted domain is refused. That is the emergency brake.
- The policy file is **re-read on every request**. In the demo we edit it live and the next call changes behaviour with no restart. Do this on screen.

**Checks after the level is known:** the skill must exist (`unknown_skill`), must be allowed for the level (`forbidden_skill`), and the input must fit the size limit (`too_long`).

**Status codes carry meaning, and the audience should notice:**
- `401` means "I do not know who you are" (identity failures).
- `403` means "I know who you are, and the answer is no" (policy failures).
- `413` means too large. `502` means the agent behind us failed.

**Audit:** every decision, allow or deny, goes to `audit.log.jsonl` with DID, skill, level, code and reason. Show `python client.py audit`. Say: when something goes wrong in a multi-agent system, this is the first file you will want.

---

## 5. "Negotiation" (11–13 min)

**Be precise here.** The gateway does not run a multi-round bargaining protocol. What it does is the part of negotiation that matters for agents: **agree on who you are, what you may ask for, and on what terms, before any work happens.** Say it that way.

**Say:**
- **Discovery first**: the agent learns what exists. In the demo `python client.py agents` lists the ACP agents (`GET /agents`); in A2A that is the Agent Card. The caller asks for a **skill** by name (`ask`, `summarize`), not for a specific agent. The gateway maps skill to agent (`SKILL_TO_AGENT`), so the caller does not need to know the internal layout.
- **Terms are decided by the counterparty's level.** Alice and Bob send the same kind of request and get different outcomes. Bob asking for `summarize` is refused, with the reason and his level in the response. Bob asking `ask` with a short question is accepted.
- **The response is explicit**, so the caller can adapt: `decision`, `code`, `reason`, and on success `level`, `trust_source` (explicit entry or domain), and the `agent` that served it. A caller that gets `too_long` can shorten and retry. One that gets `forbidden_skill` knows it needs a different relationship, not a retry.
- **Trust is negotiated outside the request, once.** The partnership agreement ends up as a line in the policy file. Per request, the gateway only checks it. That is how it stays fast and predictable.

**If asked "is this ANP negotiation?":** ANP defines a richer layered protocol, including meta-protocol negotiation between agents. We implement the identity layer and the policy decision. Say that clearly and avoid claiming more.

**Link to ACP/A2A:** ACP has merged into A2A (August 2025). The lesson is not "which protocol wins", it is that discovery and messaging need an identity and policy layer on top, and that layer is what we built.

---

## 6. Demo flow, limits, close (13–15 min)

**Demo order (`python client.py scenarios` runs these 10, then `audit`):**
1. Alice asks (internal) and Alice summarizes (internal) → both allowed.
2. Bob asks (partner) → allowed. Bob tries `summarize` → `403 forbidden_skill`.
3. Dave, not listed, asks → allowed through **domain trust** (org-b → partner).
4. Mallory (unpublished DID) → `401 unknown_did`.
5. Tampered message → `401 bad_signature`. Replay of a used message → `401 replay`.
6. Bob sends 600 characters → `413 too_long`. Alice with a 1-hour-old timestamp → `401 stale`.
7. Optional live edit: add Bob's DID to `denylist` in `trust_policy.json`, call again → `403 denylisted`, no restart.
8. `python client.py audit` → the full trail of allow and deny decisions.

**Honest limits (say them, it builds trust):**
- DID documents come from a local folder, not fetched over HTTPS from the domain.
- Nonces are in memory, so a gateway restart forgets them (a request is still bounded by the 300-second window).
- No TLS, no rate limiting, no key rotation or revocation list.
- The gateway trusts the ACP agent behind it; that hop is plain HTTP on localhost.
- The `/health` endpoint and the policy file are unauthenticated and unprotected here.

**Closing line:** *Protocols let agents talk. A gateway decides whether they should. Identity proves who, policy decides what, and the audit log proves what happened.*

**Three takeaways to put on the final slide:**
1. Identity: DID + signature, no shared secrets.
2. Authorization: trust levels from policy, federation by domain, denylist as emergency brake.
3. Accountability: every decision is logged, allow and deny.

---

## Likely questions

| Question | Short answer |
|---|---|
| Why not just API keys? | Keys are shared secrets: copyable and reusable. Signatures are per request, and the private key never leaves the agent. |
| Why not OAuth / mTLS? | They work, and many real deployments use them. DIDs add domain-anchored identity that does not need a central authorization server between organizations. |
| Where does the DID document really live? | At the organization's domain over HTTPS (for `did:wba`, a well-known path under the domain). The demo uses a folder as a stand-in. |
| What if a key is stolen? | Remove or replace the DID document and add the DID to the denylist. Rotation and revocation are not built into the demo. |
| Does the gateway see the message content? | Yes, it must, to enforce limits. Say so; for sensitive data add end-to-end encryption on top. |
| Can the LLM decide trust? | Avoid it. Trust decisions should be deterministic and auditable, which is why they live in a policy file, not a prompt. |
| Can the caller skip the gateway? | Only if the ACP agent is exposed. In production the agent listens on a private network, reachable only from the gateway. |
