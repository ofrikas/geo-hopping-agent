# 05 · Validation and KPIs

No published standard sets an auto-close bar, so the thresholds below are this design's own. Tune them per tenant during these steps.

## Validation before enabling

```mermaid
flowchart LR
    BT["1 · Backtest<br/>100 resolved Cases<br/>0 compromises auto-closed"] --> ST["2 · Scenario tests<br/>every change<br/>+ live AiTM kit"]
    ST --> GR["3 · Gradual rollout<br/>VPN ranges first<br/>escalation last"]
    GR --> RS["4 · Random sample<br/>weekly, by reason tag<br/>kill switch ready"]
```

1. **Backtest** the Rules on a set of Cases already resolved by analysts (start with 100). Report the percentage where the Agent's Recommendation matches the analyst's resolution, per Recommendation and per reason tag. The bar: **zero confirmed compromises auto-closed**. With 100 Cases, zero misses only bounds the miss rate below about 3% (rule of three), so the backtest is a gate, not proof; random sampling keeps checking. A resolution can be wrong too, so check missed compromises against known incidents.

2. **Scenario tests** run on every change, and the Agent must classify each one correctly.
   - Must **escalate**: a stolen token that passed MFA (AiTM); a mailbox rule made hours after the hop.
   - Must go to **review**: a non-interactive far sign-in from an IP the session never used interactively; a lone residential proxy; a privileged account; a missing required source.
   - Must **auto-close**: travel the re-check finds possible; a customer's VPN range or SSE egress; a customer-confirmed pattern.
   - Once before rollout, a **live attack simulation** runs a real AiTM phishing kit against a test tenant, and the Agent must escalate it.

3. **Gradual rollout**, one criterion and a few tenants at a time, with the rollback trigger set in advance. While an analyst confirms each escalation, that criterion runs in shadow mode: measure agreement.
   - **Customer VPN ranges go first:** the customer supplies them, so they are checkable evidence of its own network.
   - **SSE/SASE ranges** follow, only for a vendor the customer confirms it uses, since every tenant of that vendor shares them.
   - Other Auto-close criteria come next.
   - **Escalate to customer goes last**, because it reaches the customer directly; until then an analyst confirms each one.

4. **Random sample testing for auto-closed Cases.** Each week an analyst re-reviews a random sample of auto-closed Cases by reason tag, and every verdict goes back to the verdict store. Every `reduced-visibility` close enters the sample. A kill switch per criterion and per tenant stays ready, and egress lists are reviewed periodically, since they go stale.

## KPIs

| KPI | What it tells you |
|---|---|
| **Auto-close precision** and **missed true positives** | Share of auto-closes the weekly random sample confirms benign; compromises closed (target: 0). |
| **Automation rate** | Share of Cases closed or escalated with no analyst. |
| **Escalation acceptance** | Share of escalations the customer confirms as real. This is the core problem, measured. |
| **Description step usefulness** | Analysts rate each 5W brief: did it save them a check? |
| **Description step cost and time** | Cost and p95 time per run, measured. They replace the estimates in [04](04-description-step.md). |

One more operational signal worth alerting on: **disposition drift**. A sudden jump in auto-closes often means broken enrichment returning empty-but-OK.

---

[← The Description step](04-description-step.md) · [Next: Roadmap →](06-roadmap.md)
