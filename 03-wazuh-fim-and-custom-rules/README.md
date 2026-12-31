# Lab 03: Wazuh FIM & Custom Detection Rules (`T1565.001`)

## Objective
Configure real-time File Integrity Monitoring (FIM) in Wazuh for a critical test directory (`/tmp/fim-test/`) and engineer a custom detection rule (`100101`, level 12) mapped to **MITRE ATT&CK T1565.001 (Stored Data Manipulation)**, validating end-to-end telemetry from agent capture to Threat Hunting triage.

## Environment
- **Host / Agent:** Ubuntu 26.04.1 LTS (`octamonster2-ubuntu`, agent `001`)
- **SIEM Stack:** Wazuh v4.9.0 (single-node Docker / Docker Compose)
- **Monitored Path:** `/tmp/fim-test/critical_app.conf` (realtime `syscheck`)
- **Ruleset File:** `local_rules.xml` (`syscheck,fim_custom`)

## Detection Engineering (`local_rules.xml`)
Custom rule `100101` correlates base FIM events (`550` modified, `554` added) on `/tmp/fim-test/` and elevates severity to level `12` with MITRE ATT&CK mapping:

- **Rule ID:** `100101`
- **Level:** `12`
- **Groups:** `syscheck, fim_custom`
- **MITRE ATT&CK:** `T1565.001` — *Impact* / *Stored Data Manipulation*

## Troubleshooting & Operational Hardening
1. **Rule ID Collisions (`WARNING: (7612)`):** Resolved duplicate rule IDs in `/var/ossec/etc/rules/local_rules.xml` so `100101` remained unique and active.
2. **Container File Permissions (`WARNING: (1103)`):** Corrected ownership and mode after `docker cp` operations (`chown wazuh:wazuh`, `chmod 640`) and ensured `docker exec` commands ran against `single-node-wazuh.manager-1`.
3. **Ruleset Validation:** Verified zero syntax or permission errors with `wazuh-analysisd -t` before restarting the manager.

## Validation & Evidence
Triggered file creation and modification in `/tmp/fim-test/critical_app.conf` and verified detection across three views:

- **Threat Hunting (`rule.id: 100101`):** Confirmed **2 hits** (`Dec 28, 2026 @ 02:07:55.259` and `02:07:58.264`) for `octamonster2-ubuntu` at level `12` (`./screenshots/01-threat-hunting-100101.png`).
- **FIM Dashboard (`rule.groups: syscheck`):** Confirmed `added` (50%) and `modified` (50%) activity attributed to `octavio` on `/tmp/fim-test/critical_app.conf` (`./screenshots/02-fim-dashboard.png`).
- **Document Details (Event Inspector):** Confirmed `rule.mitre.id: T1565.001`, `syscheck.mode: realtime`, `syscheck.diff` (`1a2 > config_version=2 # modified`), and before/after hashes (`md5`, `sha1`, `sha256`) (`./screenshots/03-event-details-t1565.001.png`).

## Repository Artifacts
- `local_rules.xml` — Custom FIM detection rule configuration
- `README.md` — Lab documentation, troubleshooting notes, and validation summary
- `screenshots/` — Sanitized dashboard and event-detail evidence
