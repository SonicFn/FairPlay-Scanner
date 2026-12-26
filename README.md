<p align="center">
  <img src="assets/aurora-header.jpg" alt="FairPlay Scanner — Aurora" width="100%">
</p>

<p align="center">
  <img src="assets/fairplay-mark.svg" width="88" height="88" alt="FairPlay Scanner shield mark">
</p>

<h1 align="center">FairPlay Scanner</h1>

<p align="center"><strong>Defensive anti-cheating triage for supervised Fortnite prize customs.</strong></p>

<p align="center">Specific evidence · Declared coverage · Privacy by design · Human review</p>

<p align="center">
  <a href="docs/VALIDATION.md"><img alt="Status: beta calibration" src="https://img.shields.io/badge/status-beta%20calibration-8B5CF6?style=flat-square"></a>
  <img alt="Scope: internal Sonic" src="https://img.shields.io/badge/scope-internal%20Sonic-22D3EE?style=flat-square">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-0B1120?style=flat-square">
</p>

<p align="center">
  <a href="#principles">Principles</a> · <a href="#intended-operating-model">Operating model</a> ·
  <a href="#limits">Limits</a> · <a href="PRIVACY.md">Privacy</a> ·
  <a href="docs/VALIDATION.md">Validation</a> · <a href="SECURITY.md">Security</a>
</p>

> [!IMPORTANT]
> **Internal beta calibration.** FairPlay Scanner is not distributed to other
> servers and is not yet relied on for sanctions, exclusions, or prize
> decisions. It does not prove that a player is clean and does not replace
> Epic's anti-cheat systems.

FairPlay Scanner is a portable, one-tap Windows tool built by **Sonic** for
supervised checks in Sonic Fortnite prize customs. It is being calibrated to
help admins review observable evidence when a player is flagged, without
turning generic suspicion into an accusation.

Maintained by **SonicFn**.

## Why it exists

Prize customs can be harmed by DMA devices, unauthorized input hardware,
macro/remapping tools, HWID spoofers, suspicious drivers, and execution traces
of known cheating software. Organizers need evidence categories they can review
and explain to a player, not a black-box accusation.

## Principles

| Principle | Meaning |
|---|---|
| **Specific evidence** | Common player software is context unless a specific cheating-relevant signal is present. |
| **Coverage honesty** | Unmeasured sources are declared instead of being presented as complete. |
| **Human decision** | Admins receive evidence and clarification questions; the scanner does not automatically ban anyone. |
| **Data minimization** | Personal documents, photos, messages, passwords, and full browsing history are not collected. |

## Intended operating model

After calibration and formal enablement in published Sonic rules:

1. A flagged player launches the portable scanner during a supervised call,
   with screen sharing and Fortnite closed.
2. The scanner does not require persistent installation, install a service or
   kernel driver, inject into Fortnite, or continue monitoring after closure.
3. It examines security-relevant Windows metadata and candidate artifacts.
   Reports contain redacted evidence, not personal content.
4. Admins receive a short outcome, a detailed PDF, and a technical JSON report
   through a restricted organizer channel. Admins must treat a report as valid
   only when correlated with the session observed in the call.

Planned admin outcomes after formal enablement:

| Outcome | Meaning |
|---|---|
| **PUÒ GIOCARE** | No evident issue in this check; not a certification of cleanliness |
| **CHIEDI PRIMA** | Clarification required before proceeding |
| **NON PAGARE ORA** | Pause the prize decision pending human review |
| **SCAN INCOMPLETO: PAUSA** | Coverage is insufficient; pause and repeat or review |

## Limits

Perfectly spoofed DMA firmware, an AI cheat running on a second PC, and
pass-through input hardware programmed elsewhere may leave no reliable local
trace. Traces can also be deleted. FairPlay Scanner therefore reports
observable evidence and missing coverage; it never certifies a PC as clean.

## Documentation

| Document | Purpose |
|---|---|
| [Privacy and data handling](PRIVACY.md) | Data categories, access, retention, and player rights |
| [Tournament rules](docs/TOURNAMENT_RULES.md) | Player notice and current beta status |
| [Validation and calibration](docs/VALIDATION.md) | Release gates and current validation state |
| [Security policy](SECURITY.md) | Reporting, build integrity, and defensive scope |
| [Rights and independence](LICENSE.md) | Documentation rights and non-affiliation |

## Project boundaries

Documentation only: source code, operational indicators, player reports, and
credentials remain private. Independent project, not affiliated with Epic
Games, Fortnite, Discord, or Anthropic.

---

Last reviewed: 2026-12-21 · Maintained by SonicFn

<sub>Sonic Defence V1 · l'IA di AldoZ per la FairPlay Suite</sub>
