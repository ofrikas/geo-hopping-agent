<h1 align="center">Geo-Hopping Agent</h1>

<p align="center">
  <b>An open design for triaging Impossible Travel alerts: close the benign ones safely, and escalate only on proof of compromise.</b>
</p>

<p align="center">
  <a href="media/geo-hopping-agent.mp4">
    <img src="media/video-poster.png" width="820" alt="Watch the 4-minute explainer video">
  </a>
  <br>
  <sub>▶ <a href="media/geo-hopping-agent.mp4"><b>Watch the 4-minute explainer</b></a> · narrated, with captions</sub>
</p>

<p align="center">
  <img alt="Type: design" src="https://img.shields.io/badge/type-design%20spec-2F5BD3">
  <img alt="Domain: SOC / MDR automation" src="https://img.shields.io/badge/domain-SOC%20%2F%20MDR%20automation-22252B">
  <img alt="Identity: Entra ID / M365" src="https://img.shields.io/badge/mapped%20to-Entra%20ID%20%C2%B7%20M365-596070">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-2E7D32">
</p>

---

## The problem

An Impossible Travel rule (here called a **Geo-Hopping alert**) fires when the same user signs in successfully from two places too far apart for the time between them. In practice it is one of the noisiest detections a SOC runs:

- **Too many alerts.** One benign cause, such as a user on a VPN, fires on every session. One issue becomes N alerts.
- **Escalations that come back benign.** An unusual location is escalated as if it proved an attacker.

The rule uses city-level GeoIP and nothing else. It has no memory of the user, of the organisation's own egress, or of what the customer already said was fine. [Why it's noisy →](docs/01-why-its-noisy.md)

## The core idea

> **An anomaly is not evidence.**

A new country, a new device or an unknown VPN only says *"unusual"*. That goes to an analyst. Only **evidence of compromise**, meaning an attacker action, a stolen session, or attacker infrastructure backed by a second signal, escalates. Auto-close happens only when a benign explanation is **proven**.

## How it works

The **Agent** groups alerts into a **Case**. Fixed, ordered **Rules** (steps A–H) then pick exactly one outcome. The first terminal wins.

```mermaid
flowchart TD
    A([New Geo-Hopping alert]) --> AG["A. Aggregate into a Case<br/>(user + far country, 24h)"]
    AG --> EN[B. Enrich]
    EN --> CH{{"C. Exact repeat of<br/>an open Case?"}}
    CH -- no --> REQ{{"D. Required<br/>data missing?"}}
    REQ -- no --> ESC{{"E. Evidence of<br/>compromise?"}}
    ESC -- no --> HS{{"F. Any<br/>hard-stop?"}}
    HS -- no --> BEN{{"G. Proven benign<br/>explanation?"}}
    BEN -- no --> REV(["H. Route to<br/>analyst review<br/>+ 5W brief"])
    CH -- yes --> KEEP(["Add to the Case<br/>(an Auto-close<br/>stays closed)"])
    REQ -- yes --> REV1([Route to<br/>analyst review])
    ESC -- yes --> E([Escalate<br/>to customer])
    HS -- yes --> REV2([Route to<br/>analyst review])
    BEN -- yes --> C([Auto-close<br/>as benign])
    classDef esc fill:#FBECEA,stroke:#C0392B,color:#22252B
    classDef ok fill:#E8F4E9,stroke:#2E7D32,color:#22252B
    classDef rev fill:#FDF4E3,stroke:#B5730A,color:#22252B
    class E esc
    class C ok
    class REV,REV1,REV2 rev
```

| Outcome | When |
|---|---|
| 🟥 **Escalate to customer** (E) | Evidence of compromise by the far session: **one Tier A** signal, or **two independent Tier B** signals. |
| 🟩 **Auto-close as benign** (G) | All required data is present, nothing fired at E or F, **and** one explanation is proven: travel is possible after the re-check, the far IP is known egress, or the customer confirmed this exact pattern. |
| 🟨 **Route to analyst review** (D, F, H) | Everything else: missing data, a hard-stop (privileged account, unknown device, a new user, a single Tier B), or no proven explanation. |

Two ordering choices carry most of the safety:

- **E comes before G**, so "travel is possible" or "known VPN" can never close an account that shows compromise.
- **Every Auto-close is provisional for 24h.** New audit events from the far session re-run E, so a mailbox rule created an hour later still escalates.

An LLM writes the analyst's **5W brief** (Who, What, When, Where, Why) for Cases routed to review. **It never decides.** Closing a compromised account is the expensive mistake, so that decision stays deterministic, testable and auditable.

## One alert, three stories

`j.smith@example.com` signs in from New York at 09:00, then from Lagos at 09:18.

| | Benign | Attacker | Anomaly only |
|---|---|---|---|
| **Lagos sign-in** | MFA on own compliant laptop; Private Relay egress IP | New York's session ID on a new ASN; `axios`; residential proxy | MFA on own compliant laptop; residential proxy |
| **Far session, 24h** | Usual files | `New-InboxRule`: forward "invoice" mail to Gmail | Usual files |
| **Outcome** | 🟩 Auto-close, `known-egress:private-relay` | 🟥 Escalate, urgent: revoke sessions, remove the rule, reset credentials | 🟨 Analyst review: the brief names the proxy as the open question |

## Documentation

| | |
|---|---|
| [01 · Why it's noisy](docs/01-why-its-noisy.md) | Three groups of noise, and the two causes behind the two symptoms |
| [02 · The Agent and its Rules](docs/02-the-agent.md) | Enrichment sources, steps A–H, the three outcomes, customer verdicts, the data flow |
| [03 · Evidence of compromise (Node E)](docs/03-evidence-of-compromise.md) | Attribution, Tier A / Tier B, and the full signal table with log sources and benign look-alikes |
| [04 · The Description step](docs/04-description-step.md) | The LLM's job, its guardrails, and the 5W brief |
| [05 · Validation and KPIs](docs/05-validation-and-kpis.md) | Backtest, scenario tests, gradual rollout, random sampling, and what to measure |
| [06 · Roadmap](docs/06-roadmap.md) | Investigation and mitigation agents, fixing the detection upstream, delivery order, known limitations |
| [Glossary](docs/glossary.md) | The terms used throughout |

## Using this design

- **Written for an MDR / MSSP** that triages alerts across customer tenants. For an in-house SOC, read *customer* as the business or IT owner who confirms a verdict.
- **Field names are Microsoft Entra ID / Microsoft 365**, because that is where they are concrete. Okta and Google Workspace map to the same checks: session reuse, MFA events, admin and app grants.
- **The thresholds are starting points, not standards.** No published standard sets an auto-close bar. Values such as ≥25 files in 3 minutes, 6h, 14 days and 72h are meant to be tuned per tenant during the backtest.
- **The tier table is data.** If your backtest shows a signal behaves differently in your environment, move it between tiers. One row changes, and the scenario tests show the effect.

Issues and pull requests with field experience are welcome, especially new benign look-alikes and new Tier A signals.

## Sources

1. MaxMind, [GeoIP2 City Accuracy Comparison](https://www.maxmind.com/en/geoip2-city-accuracy-comparison)
2. Microsoft Learn, [What are risk detections? (Atypical travel)](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-risks)
3. Microsoft Learn, [Defender for Cloud Apps anomaly detection policies](https://learn.microsoft.com/en-us/defender-cloud-apps/anomaly-detection-policy)

## License

[MIT](LICENSE) © 2026 Ofri Kastenbaum
