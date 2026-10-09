# Glossary

**Geo-Hopping alert**: an Impossible Travel alert. The same user authenticates successfully from two locations whose distance can't be covered in the time between them.

**Agent**: the whole automation that handles a Geo-Hopping alert end to end and outputs one Recommendation. Made of the Rules and the Description step.

**Rules**: the fixed part of the Agent: enrichment, hard-stops, and the criteria for each Recommendation. The Rules make every decision.

**Description step**: the small LLM part of the Agent. Runs only when the Rules route a Case to analyst review, and writes the 5W brief from what is already in the Case. No tools, no memory. Never decides a Recommendation.

**Case**: one or more Geo-Hopping alerts for the same user and the same far-side country inside the aggregation window, handled as one issue with one Recommendation. *Avoid* "event" (that means a single sign-in).

**Recommendation**: the Agent's output for one Case; exactly one of: Auto-close as benign, Escalate to customer, Route to analyst review.

**Anomaly**: something unusual about the alert (new country, new device, unknown VPN) that stops the Agent vouching for it. Routes to an analyst; never escalates by itself. A single Tier B signal on its own is an anomaly.

**Evidence of compromise**: a sign that an attacker is or was in the account: an attacker action, a stolen session, or attacker infrastructure on a successful sign-in, attributed to the far sign-in. It needs either one decisive signal (Tier A) or two independent supporting signals (Tier B); attacker infrastructure is only ever supporting. The only thing that escalates to the customer.

**Tier A / Tier B**: Tier A signals escalate alone; Tier B signals need a second, independent Tier B from a different row. All E3 (far-IP) flags together count as one.

**Hard-stop**: a condition that rules out Auto-close regardless of any other evidence.

**Known egress**: IP ranges the customer's users legitimately exit from: the customer's own VPN, and SSE/SASE or Private Relay ranges for a vendor the customer confirms it uses.

**Customer verdict**: a benign/malicious answer from the customer's authenticated SOC contact. A benign verdict on a personal artefact becomes a user-scoped, 30-day entry.

**5W brief**: the summary handed to an analyst on Route to analyst review: Who, What, When, Where, Why.

**Mitigation agent**: a future idea, not part of the Agent: automatic, reversible containment on evidence of compromise, before an analyst opens the Case.

---

[← README](../README.md)
