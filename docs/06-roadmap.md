# 06 · Roadmap

> Agents for novelty. Rules for correctness.

## Ideas beyond the Agent

- **Investigation agent.** For Cases routed to review, an agent with read-only, tenant-scoped tools (sign-in history, IP lookup, post-login activity) runs the analyst's first checks and proposes a hypothesis. The analyst still decides.
- **Mitigation agent.** On Tier A evidence only, opt-in per customer: revoke sessions and undo what E1 found; disabling an account needs human approval. Least-privilege identity, every action logged and reversible, a kill switch.
- **Fix the detection upstream.** The top closure reasons become tuning input for the detection product.
- **Cross-customer intelligence.** Attacker infrastructure confirmed at one customer becomes E3 threat intel for all.

## Suggested delivery order

The full design is a lot to ship at once. Each criterion sits behind its own per-tenant flag, so it can be delivered in slices:

1. **First slice:** aggregation (A, C) + the D fail-safe + auto-close on *customer VPN ranges only* + a templated brief for everything else. Aggregation alone cuts volume a lot.
2. **Next:** Tier A escalations as *recommendations* that an analyst confirms.
3. **Then:** SSE ranges, the verdict feedback loop, the LLM brief, and auto-escalation last.

## Known limitations

- **The 24h provisional window is a cost/coverage choice.** An attacker who waits longer is not caught by this Agent's re-run (other detections, for example inbox-rule alerts, may still fire). Better: keep re-running E while the far session's tokens are valid, and set the window from the delay distribution in real incidents.
- **The new-device hard-stop lowers the automation rate** (new phones, BYOD, no device ID). It is a deliberate fail-safe; measure it, and if it dominates, relax it for compliant, managed devices registered from a *home* session.
- **No volume estimate.** The expected auto-close rate depends on your data. Start from your existing closure reasons, then the backtest.
- **Microsoft-centric field names.** Normalize events into one schema with per-IdP adapters; the checks map one to one.
- **Data blast radius isn't used in priority yet.** A geo-hop on an account that can reach sensitive data matters more than one that can't; how much sensitive data the identity can reach is a natural input to priority and hard-stops.

---

[← Validation and KPIs](05-validation-and-kpis.md) · [Glossary →](glossary.md)
