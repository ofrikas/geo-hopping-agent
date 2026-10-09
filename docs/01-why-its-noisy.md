# 01 · Why it's noisy

The rule raises a Geo-Hopping alert (Impossible Travel) when two successful sign-ins are too far apart for the time between them. It uses city-level GeoIP and nothing else. The noise falls into three groups.

## 1. The location is wrong

- **GeoIP city is unreliable:** MaxMind's within-50 km hit rate ranges from 29% to 100% by country.<sup>[1](#sources)</sup>
- Every GeoIP lookup carries an accuracy radius; the rule treats the point as exact.
- Anycast addresses geolocate to the routing point, not the user.
- Mobile carriers may route roaming traffic home or break out locally; the IP alone doesn't say which.

## 2. The location is right, but the user isn't there

- **VPN and SSE/SASE egress** (Zscaler, Netskope, Prisma Access): the IP is the provider's exit node.
- iCloud Private Relay shows an approximate location, or only country and time zone; a mode change or relay rotation moves the city.
- Cloud-hosted apps and VDI sign in from the data centre, not from the user's device.
- **Non-interactive sign-ins:** token refreshes can log the IP where the token was first issued.

## 3. The logic has no memory

- **No aggregation:** one cause (a user on a VPN) fires every session, so one issue becomes N alerts.
- **No per-user history:** the rule doesn't know the user's devices or account age. The vendors learn each new user first: Entra's own distant-sign-in check (*Atypical travel*) for 14 days or 10 sign-ins,<sup>[2](#sources)</sup> Defender for Cloud Apps for 7 days.<sup>[3](#sources)</sup>
- **No known-egress list:** the customer's own gateways (an office, the corporate VPN) have known IPs, yet still alert.
- **No organisation-level suppression:** both vendors suppress VPNs and locations other users in the organisation use regularly;<sup>[2, 3](#sources)</sup> the rule alerts on them.
- **No feedback:** a pattern the customer already confirmed benign is escalated again.

## Two causes, two symptoms

| Cause | Symptom |
|---|---|
| **The logic has no memory.** One benign pattern fires again and again, and nothing records the customer's verdict. | **Volume** |
| **An anomaly is treated as evidence.** An unusual location is escalated as if it proved an attacker, when it only says "unusual". | **Escalations that come back benign** |

The wrong location and most of the missing memory are product-level logic: the identity vendors should fix them for every customer, and the [roadmap](06-roadmap.md) pushes them upstream. Until then the Agent covers them, but its real target is the middle group: **the location is right, but the user isn't there.**

## Sources

1. MaxMind, [GeoIP2 City Accuracy Comparison](https://www.maxmind.com/en/geoip2-city-accuracy-comparison)
2. Microsoft Learn, [What are risk detections? (Atypical travel)](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-risks)
3. Microsoft Learn, [Defender for Cloud Apps anomaly detection policies](https://learn.microsoft.com/en-us/defender-cloud-apps/anomaly-detection-policy)

---

[← README](../README.md) · [Next: The Agent and its Rules →](02-the-agent.md)
