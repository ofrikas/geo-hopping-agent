# 03 · Evidence of compromise (Node E)

## Anomaly ≠ evidence

An **anomaly** (new country, new device, unknown VPN) only says "unusual", so it goes to an analyst. **Evidence** says an attacker is, or was, in the account. Escalating only on evidence is what removes the benign escalations.

- **Tier A** signals escalate alone: only an attacker has a reason to do them.
- **Tier B** escalates only with a second, **independent** Tier B (a different row in the table below; all E3 flags count as one).
- **One Tier B alone is an anomaly:** hard-stop F, then an analyst.

```mermaid
flowchart LR
    E0["E0. Tag each event<br/>far, home or unknown"] --> Q1{{"E1. Tier A<br/>attacker action?"}}
    Q1 -- no --> Q2{{"E2. Tier A<br/>session theft?"}}
    Q2 -- no --> Q3{{"E3 adds far-IP flags.<br/>Two independent Tier B<br/>from any row?"}}
    Q3 -- no --> F(["Go to F: none,<br/>or one Tier B = anomaly"])
    Q1 -- yes --> X1([Escalate:<br/>attacker action])
    Q2 -- yes --> X2([Escalate:<br/>session theft])
    Q3 -- yes --> X3([Escalate:<br/>two signals])
```

*Strongest evidence first: proof of harm (E1), proof of theft (E2), then only a bad origin (E3).*

Why independence matters: Tor, hosting and a threat-intel hit on the same IP are one fact ("bad IP") counted three times. Two different rows are two different facts.

## E0 · Attribution comes first

E1 asks what the **far session** did, not the account: the real user making a mailbox rule from home is not evidence. Each post-sign-in event is tagged *far*, *home* or *unknown* by its strongest link:

| Link | Fields | Window |
|---|---|---|
| Same **session or token ID** | sign-in `sessionId`, `uniqueTokenIdentifier`; audit `AppAccessContext.AADSessionId` | none |
| Same **IP** | `ClientIP`, Entra audit `initiatedBy.user.ipAddress` | 6h for persistence, 24h for data access |
| Same **device + client** | | 6h for persistence, 24h for data access |

Attackers persist fast and steal slowly, hence the two windows. *Unknown* is never evidence, but it goes into the 5W brief.

## E1–E3 · The signals

Microsoft 365 / Entra ID names; Okta and Google Workspace map to the same checks. **A passed MFA never clears E2:** stolen-token (AiTM) attacks pass MFA by design.

| Signal · log source | Test that makes it evidence | Benign look-alike, ruled out by |
|---|---|---|
| **E1 Mailbox rule** · `New-InboxRule`, `UpdateInboxRules`, `Set-Mailbox` | **A:** forwards outside the organisation, or hides mail (delete, move to RSS Feeds) on finance words. Any other rule is not a signal. | Newsletter filing; forwards to the user's own domain. |
| **E1 MFA method or device** · *User registered security info*, *Add device* | **B:** added within 6h of the far sign-in, or a new phone number from a country that isn't the user's | A new phone, registered from the home session. |
| **E1 App consent** · *Consent to application* | **A:** a non-admin consents to an app new to the tenant, with mail or file scopes plus `offline_access` | Apps already used in the tenant. |
| **E1 Data access** · data-security telemetry, `FileDownloaded`, `MailItemsAccessed` | **A:** ≥25 files in 3 min; Bind `OperationCount` ≥100; `IsThrottled`; `AnonymousLinkCreated` on sensitive data, **and** above the user's 30-day p99. **B:** above p99 only. | Sync clients (OneDrive, Outlook) excluded; usual volume stays below the user's p99. |
| **E2 Token replay** · `sessionId`, country, ASN | **A:** same session ID, another country, an ASN it never used. **B** if the new IP is known egress or a customer-verdict ASN (a VPN switched on mid-session). The session's own issuing IP is not replay. | Real travel starts a new session; CGNAT keeps the ASN. |
| **E2 Vendor verdict** · Entra ID Protection, Defender XDR | **A:** *Attacker in the Middle*; *Stolen session cookie was used*; *Anomalous token* at high risk. **B:** *Anomalous token*, low or medium. | Low and medium also fire on benign token use. |
| **E2 Script client** · `userAgent` | **B:** `python-requests`, `axios`, `node` | Developers; easy to fake, so never A. |
| **E2 MFA fatigue** · `500121` + detail text; *User reported suspicious activity* | **A:** ≥5 denials in 10 min, then success from the same IP; or a fraud report | One missed push; the detail text separates unanswered from denied. |
| **E3 Far IP**, successful sign-in · MaxMind `is_residential_proxy`, `is_tor_exit_node`; TI; ASN type | **B only:** residential proxy or Tor; active TI hit (updated in 14 days, above your threshold); hosting or VPN | Known-egress list; a customer verdict (VPN or hosting only). |

### Field notes

- `500121` is a failed strong-auth (MFA) step. The detail text tells "denied" apart from "no response".
- `MailItemsAccessed`: *Bind* means individual items were accessed. `IsThrottled` means Exchange stopped logging binds after a burst, which is itself a signal. The event depends on licence.
- AiTM kits (for example Evilginx) relay MFA and steal the session cookie. That's why E2 looks at session and token reuse.
- Unified audit log arrival is late and variable. That's why the close is provisional and late events count by their own timestamp.

---

[← The Agent and its Rules](02-the-agent.md) · [Next: The Description step →](04-description-step.md)
