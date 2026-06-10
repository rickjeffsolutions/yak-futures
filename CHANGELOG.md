# CHANGELOG

All notable changes to this project will be documented in this file.

---

## [2.4.1] - 2026-05-29

- Hotfix for settlement trigger race condition when third-party micron test results arrive within the same block as an expiring forward (#1337) — this was causing some contracts to settle against stale fiber grade data, very bad, sorry
- Patched the 2G payload compression on the herder-side mobile UI; turns out we were sending the full order book diff on reconnect instead of just the delta since last ack (#1401)
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added support for split-grade khullu lots where a single cooperative shipment spans multiple micron diameter bands — mills can now bid on blended contracts with a defined coarseness ceiling (#892)
- Reworked the cooperative onboarding flow so that herder groups without a registered entity can still post indicative offers under a provisional ID while their paperwork clears; this was blocking like six co-ops in Övörkhangai for two months (#441)
- Overhauled offline queue handling so forward contract confirmations survive a full radio blackout and sync correctly when connectivity resumes — tested against simulated 40-minute outages at the Ulaanbaatar staging environment
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Fixed an edge case where Italian mill counterparties with VAT IDs containing a certain character sequence were getting rejected at contract signing due to a validation regex that I clearly wrote at midnight (#1288)
- Improved micron test result ingestion pipeline to handle the two PDF formats that the Mongolian Textile Testing Center actually sends in the wild, not just the format documented in their API spec
- Minor fixes

---

## [2.2.0] - 2025-08-17

- First stable release of the forward contract settlement engine — khullu lots up to 500kg now fully supported with automatic grade-adjusted pricing against the reference micron index (#209)
- Rebuilt the SMS fallback notification layer for herders who lose data entirely; confirmations now go out as concatenated SMS with a short numeric contract code they can read back over voice if needed (#318)
- Switched fiber grade classification from a manual dropdown to structured input tied directly to the third-party test certificate fields, which should cut the mismatch disputes that have been clogging the resolution queue