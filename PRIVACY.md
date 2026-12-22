# Privacy and Data Handling

FairPlay Scanner is an internal Sonic beta in calibration. It is not
distributed to other servers and is not yet relied on for prize decisions.

## Purpose

During calibration, reports are used to validate detection quality, coverage,
false positives, and admin review. If formally enabled after calibration, the
purpose will be to assess whether observable evidence requires clarification
before a prize decision. Reports support human admins; they are not automatic
proof of cheating.

## Data categories

Reports may include:

- processes, installed software, startup and persistence indicators;
- drivers, devices, and hardware topology;
- execution traces and relevant browser-download metadata (file name, domain,
  and date);
- system posture, scan coverage, timestamps, and hardware identifiers in
  hashed form only.

Reports contain redacted technical evidence, not full personal content.
FairPlay Scanner does not collect personal documents, photos, chat or message
content, passwords, or full browsing history. It does not record the screen,
monitor gameplay, inject into Fortnite, or continue monitoring after closure.

Hashed hardware identifiers are pseudonymous personal data, not anonymous data.

## Access

Reports are sent to a restricted Discord channel available only to authorized
Sonic admins. Admin accounts must use multi-factor authentication. Reports
must not be forwarded publicly or used for unrelated purposes.

Admins see only the player's Discord ID as the account identifier. Hardware
identifiers are provided in hashed form only; raw hardware serial numbers
are never collected or shown to admins.

## Retention

- Routine reports: deleted within **30 days** of the report or the relevant
  decision, whichever is earlier.
- Dispute or fraud investigation: up to **90 days**.
- Hashed hardware records: reviewed each season and deleted within **30 days**
  after the season.
- Crash logs and emergency copies: deleted when the issue is resolved.

## Player requests

Players can open a private ticket on the Sonic custom server for clarification,
correction, deletion, false-positive concerns, and appeals. A clarification
outcome is not a public accusation.

Admins must not record the supervised call or take screenshots unless the
player is told in advance and it is necessary for a documented dispute or
security review.

---

Last reviewed: 2026-12-21 · Maintained by SonicFn
