# 04 · The Description step

The Description step **only describes**. It runs once on each Case the Rules route to analyst review, after the Recommendation is fixed, and it never decides. It has no tools and no memory: everything it needs is already in the Case.

| | |
|---|---|
| **Model** | A mid-size model (for example Claude Sonnet): fast, low-cost and reliable, since the job is describing, not reasoning. Call it through an endpoint your organisation has approved for case data. |
| **Input** | What the Agent already has: the enriched Case, the Recommendation, the reason tags, the evidence and the linked events. |
| **Output** | The five W's below. Case data goes in as one delimited data block with template tokens stripped, never inside the instructions. A reply that isn't exactly the five fields is replaced by the rules-only brief, as is a timeout. |

## The 5W brief

One line per field:

| Field | Contents |
|---|---|
| **Who** | User, role, privileged or not, account type. |
| **What** | The two sign-ins (app, MFA, device) and what happened after login. |
| **When** | Timestamps, the gap between them, fit with working hours. |
| **Where** | Both locations, ASN, IP type, accuracy radius, seen before or not. |
| **Why** | Why the alert fired and the rule that routed the Case to review. |

## Why the LLM doesn't decide

- **Auto-close is the dangerous direction.** A wrong close means an attacker stays in, so that decision must be deterministic (same input, same output), testable in CI, and auditable through a reason tag.
- **Attack surface.** User agents, device names and inbox-rule names are attacker-controlled text. An LLM in the decision path could be prompt-injected into closing.
- **Cost and latency** matter at MDR volume. The LLM goes where prose and synthesis help: the brief.

The real agent opportunity is the review queue, where the work is about novelty. See the [roadmap](06-roadmap.md).

## Cost and time

Auto-close and Escalate are rules-only: no model cost, seconds per run. The Description step is one model call per reviewed Case, about 6k tokens in and 800 out. Measure its cost and p95 time during validation and rollout.

---

[← Evidence of compromise](03-evidence-of-compromise.md) · [Next: Validation and KPIs →](05-validation-and-kpis.md)
