# 02 · The Agent and its Rules

The **Agent** is the whole automation: one Geo-Hopping alert in, one **Recommendation** out.

- **The Rules** make every decision. They are fixed and ordered, so they are testable and easy to audit.
- **The Description step** is a small LLM step that runs only on Cases routed to analyst review. It writes the 5W brief and never decides. See [04 · The Description step](04-description-step.md).

## Enrichment

A missing **required** source routes the Case to analyst review, never to Auto-close. *Required* means the feed is connected and current. Some event types (for example `MailItemsAccessed`) depend on the tenant's licence, so their absence is never read as "nothing happened": a close made without them, or without threat intel, is tagged `reduced-visibility` and always enters the random sample (see [05 · Validation](05-validation-and-kpis.md)).

| Source | Tag | Used at |
|---|---|---|
| Sign-ins: interactive, MFA, device, user agent, session ID, the session's earlier IPs; failed MFA; Entra and Defender risk detections | required | E2, F, G |
| GeoIP, ASN and anonymizer flags (VPN, hosting, residential proxy, Tor, relay) | required | E2, E3, G |
| Known-egress list: customer VPN ranges; SSE/SASE and Private Relay ranges only for a vendor the customer confirms it uses (all its users share them) | required | E2, E3, F, G |
| User baseline: 30-day devices and activity p99 (only from sign-ins outside open or escalated Cases); account age; privileged flag | required | E1, F |
| Post-login activity: Microsoft 365 / Entra audit logs, data-security telemetry (file and data access) | required | E1 |
| Customer verdict history (E2, G) · threat intel on both IPs (E3) | nice-to-have | |

The baseline excludes sign-ins from open or escalated Cases so that attacker activity can never become "normal".

## The Rules, A to H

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
```

*The first terminal wins.*

**A · Aggregate.** Alerts are grouped into a Case (same user and far country, rolling 24h), so one cause gets one decision.

**B · Enrich** from the sources above.

**C · Deduplicate.** Only an exact repeat (same far ASN, device and signals) joins the open Case; anything new goes on through D–H, so aggregation can't hide an attack.

- A **human-owned Case** (escalated or in review) takes the alert and keeps the more severe Recommendation: a benign repeat never downgrades it, and the owner hears only of a new tag or an upgrade.
- An **auto-closed Case** takes a repeat silently if far ASN, device and reason tags match, up to a cap of 72h from its first alert. Then it goes to an analyst once (`dedup:recurring-benign`), since a never-expiring suppression is a blind spot. The answer becomes a customer verdict. Customer-confirmed and known-egress closes are exempt from the cap (egress lists are reviewed periodically instead), so the chain ends.

**D · Required data missing?** Then analyst review.

**E · Evidence of compromise?** Then escalate. See [03 · Evidence of compromise](03-evidence-of-compromise.md). The travel re-check sits in G, *after* E, so possible travel never closes a compromised account.

**F · Hard-stops.** Any of these rules out Auto-close regardless of other evidence:

- a privileged account (no verdict overrides it);
- a device not in the user's baseline (no device ID counts as not in it);
- under 14 days of history;
- a single Tier B signal.

**G · Proven benign explanation.** All required data present, nothing at E or F, **and** one explanation present:

- **Travel possible after the re-check:** distance minus both accuracy radii, never a same-country shortcut. A non-interactive far sign-in counts only on its session's issuing IP.
- **Far IP on the known-egress list.** F has already required a baseline device, so a stranger on the same relay or SSE vendor never closes.
- **Customer confirmed** this user + ASN + country (30 days).

Every close carries a reason tag.

**H · Everything else** goes to analyst review, with the 5W brief.

### The travel re-check

```text
effective_distance = max(0, great_circle(p1, p2) - radius1 - radius2)
implied_speed      = effective_distance / Δt
possible           = implied_speed <= flight-speed ceiling (≈1,000 km/h including slack)
```

No "same country, so it's fine" shortcut: New York to Los Angeles in 18 minutes is impossible too.

### Provisional close

**An Auto-close is provisional for 24h.** Every new audit event linked to the far session re-runs E, so a mailbox rule made an hour later still escalates. Late audit events count by their own time, up to 24h after the user's last audit-log arrival.

## The three Recommendations

| | |
|---|---|
| 🟥 **Escalate to customer** (E) | Evidence of compromise by the far session: one Tier A signal, or two independent Tier B signals. It carries the evidence tags, the linked events as proof, a priority (urgent if privileged or on a Tier A attacker action) and suggested containment. Its 5W summary is templated, with no LLM, so it is never delayed. |
| 🟩 **Auto-close as benign** (G) | A proven benign explanation, with a reason tag. Provisional for 24h. |
| 🟨 **Route to analyst review** (D, F, H) | A required source is missing, a hard-stop fired, or no benign explanation is proven. The Description step writes the 5W brief. |

## How customer verdicts reach the decision

- Only the customer's **authenticated SOC contact** can give a "benign" verdict, never the user whose account may be compromised.
- A **customer gateway** goes on the tenant's known-egress list.
- A **personal artefact** (a personal VPN, carrier home-routing) becomes a **user-scoped, 30-day entry** for that user, ASN and country. It clears only a VPN or hosting flag, never a residential proxy, Tor or threat-intel hit.
- Next time, that personal VPN is no longer an E3 flag, so F doesn't fire and G closes it as customer-confirmed: it auto-closes instead of going back to review or to the customer.
- Privileged accounts always go to a human.

## Data flow

```mermaid
flowchart TD
    VER[(Verdict store<br/>30 days)]
    EGR[(Known-egress<br/>list)]
    VER -- "benign verdict =<br/>user-scoped egress" --> EGR
    VER -- "past<br/>verdicts" --> P2
    EGR -- "sanctioned<br/>egress" --> P2

    DET[Geo-Hopping<br/>detection]
    SRC["Identity provider logs<br/>GeoIP / ASN / anonymizer / TI<br/>data-security telemetry"]
    BASE[(User baseline<br/>30 days)]
    CASE[(Case store)]
    AUD[(Audit log)]

    P1((1 Aggregate))
    P2((2 Enrich))
    P3((3 Decide<br/>the Rules))
    P4((4 Describe<br/>LLM step))
    P5((5 Deliver))

    LLM[Model API]
    CUS[Customer]
    ANA[MDR analyst]

    DET -- alert --> P1
    P1 <-- "open<br/>cases" --> CASE
    P1 -- case --> P2
    SRC -- "sign-ins, audit events,<br/>IP facts, data access" --> P2
    SRC -. "new far-session events,<br/>24h: re-run" .-> P1
    BASE -- "devices,<br/>activity p99" --> P2
    P2 -- "enriched case" --> P3
    P3 -- "recommendation<br/>+ reasons" --> AUD
    P3 -- "route to<br/>review" --> P4
    P4 <-. "prompt / 5W brief<br/>(trust boundary)" .-> LLM
    P4 -- "5W brief" --> P5
    P3 -- "auto-close /<br/>escalate" --> P5
    P5 -- "escalation + 5W<br/>+ containment advice" --> CUS
    P5 -- "case +<br/>5W brief" --> ANA
    CUS -- verdict --> VER
    ANA -- verdict --> VER
    CUS -- "VPN ranges,<br/>SSE vendors" --> EGR
    classDef ext stroke:#c00,stroke-width:2px,stroke-dasharray:5 3
    class LLM ext
```

The dashed red node is the only third-party trust boundary: Case content goes to the model API only for Cases routed to review.

## Worked example: j.smith, New York → Lagos

`j.smith@example.com` signs in from New York at 09:00, then from Lagos at 09:18. In all three stories A opens a Case (j.smith + Nigeria) and B–D pass; E0 links the Lagos events by session ID.

| | Story 1: benign | Story 2: attacker | Story 3: anomaly only |
|---|---|---|---|
| **Lagos sign-in** | MFA on own compliant laptop; Private Relay egress IP | New York's session ID on a new ASN; `axios`; residential proxy | MFA on own compliant laptop; residential proxy |
| **Far session, 24h** | Usual files | `New-InboxRule`: forward "invoice" mail to Gmail | Usual files |
| **E1 / E2 / E3** | – / – / – | A forward / A replay + B script / B proxy | – / – / one B proxy |
| **Outcome** | G: known egress. **Auto-close as benign**, reason `known-egress:private-relay` | **Escalate to customer**, urgent, *attacker action*: revoke sessions, remove the rule, reset credentials | F: a single Tier B. **Route to analyst review**; the brief names the proxy as the open question |

---

[← Why it's noisy](01-why-its-noisy.md) · [Next: Evidence of compromise →](03-evidence-of-compromise.md)
