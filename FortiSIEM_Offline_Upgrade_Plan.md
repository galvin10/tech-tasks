# FortiSIEM Offline Upgrade Plan — Work Log

**Purpose:** Personal documentation of the process followed to create a FortiSIEM 7.2.3 → 7.4.2 offline upgrade MOP (Method of Procedure) for a client engagement.

---

## Context

- Environment: FortiSIEM Supervisor with **no internet connectivity**.
- Upgrade path: **7.2.3 → 7.4.2**.
- Onsite support: field engineers assisting during the upgrade activity.
- Goal: produce a client-shareable MOP document (Word format) plus supporting email drafts.

---

## Process / Iterations

### 1. Initial draft
Started from a rough internal draft (raw steps: SSH login, mkdir, scp, extract, screen, upgrade.sh, phstatus, version check) and converted it into a structured Markdown document.

### 2. Simplification pass
Removed extra explanations, checklists, and the backup/snapshot section on request — reduced to plain numbered steps with a one-line description each.

### 3. Aligned to official documentation-style commands
Replaced draft commands with the exact steps/commands as documented (`mkdir -p /opt/upgrade`, `scp`, `7za x`, `screen -S upgrade`, `sh upgrade.sh` vs `python fsm_cluster_upgrade.py` depending on version, log/status file paths).

### 4. Identified missing offline-specific requirement
Flagged that the offline OS repository step was under-specified — researched and added the real Fortinet offline upgrade requirement (separate internet-connected host, 700GB storage, `fsm-sync-os-repo.sh`, transfer to Supervisor, persistent mount).

### 5. Converted to Word (.docx) format
Built the document as a `.docx` using a Node.js script with the `docx` library, since the deliverable needed to be easy to copy/paste and share with the client.
- First version used colored headings and shaded command boxes.
- Simplified on request: removed all color, removed boxes, used **bold plain text** for commands only.

### 6. Corrected against official Fortinet "Offline Installation and Upgrade" doc
User supplied the actual Fortinet documentation. Rebuilt the plan to match it exactly:
- Correct OS repo download steps (host requirements, `os-pkgs-cdn.fortisiem.fortinet.com` / `os-pkgs-r8.fortisiem.fortinet.com`, proxy config).
- Corrected the **upgrade command** to the real documented parameter: `./upgrade.sh --offline-osrepo-path /offline-repo` (previous versions were missing/wrong on this).
- Initially included Worker and Collector upgrade phases (per the doc) — later **removed on request**, since only the Supervisor upgrade was in scope.

### 7. Structural corrections
- Restructured into **two phases**: Phase 1 (build the offline OS repository) and Phase 2 (utilize the offline repository to complete the upgrade) — initially the offline-repo steps were interleaved with the upgrade steps, which was corrected to a strict two-phase order.
- Caught and fixed an internal inconsistency: an earlier version had the Supervisor "download the upgrade package from the Fortinet Support Portal" directly — which contradicted the no-internet premise. Fixed so the upgrade package is downloaded on the same internet-connected host as the OS repo, then transferred together via an external device.
- Moved the **proxy configuration appendix** to sit right after Phase 1 (where it's actually relevant), instead of after Phase 2.
- Replaced all "USB disk" / "NFS" wording with generic **"external device"** per requirement, since the actual transfer method didn't need to be specified.

### 8. Added operational/business details not in the official doc
On request, added details that go beyond the official doc but matter operationally:
- **VM snapshot** of the Supervisor before Phase 2, as a rollback point.
- **Downtime expectation**: ~3–4 hours of FortiSIEM unavailability during Phase 2.
- **Log continuity note**: Collectors buffer/hold logs during the maintenance window, so no log loss is expected.
- Re-added (after a review pass) the practical execution safeguards that had been dropped when aligning strictly to the official doc: SSH login step, running the upgrade inside a `screen` session (protects against SSH disconnects during the multi-hour window), monitoring commands (`upgrade_status_management.json`, `fsm_cluster_upgrade.log`, `screen_*.log`, archived `.xz` logs), post-upgrade `phstatus` health check, and GUI version verification.

### 9. Storage requirement clarification
Called out explicitly that **FortiSIEM 7.4.x needs ~700GB** free storage for the offline OS repo, while **7.5.x needs ~2TB** — flagged as a separate follow-up note for future upgrade planning.

### 10. Supporting email drafts
Drafted (not sent — left for the user to review/send):
- Internal team email sharing the plan and flagging the Phase 1 offline-repo requirement as an action item before the maintenance window.
- Follow-up email specifically clarifying the 700GB vs 2TB storage distinction.
- Client-facing reply email attaching the finalized MOP.

### 11. Document classification discussion
Clarified that this type of document is generally called a **MOP (Method of Procedure)** / upgrade runbook — distinct from a **SOC Integration Plan** (which covers onboarding log sources, parsers, correlation rules, SOAR/ticketing integration — functional/operational setup rather than platform version upgrades).

### 12. Final formatting decisions
- Added a company header/branding block (Method of Procedure, prepared by, onsite support) once the document was going to be shared with the client.
- Renamed the opening **"Summary"** section to **"Overview"** to avoid duplicate naming with the closing "Summary / Note" section.
- Kept a closing **"Summary / Note"** section restating key pre-requisites and constraints (storage, external device, snapshot, downtime, log buffering) for quick reference.

---

## Open Items / Flagged But Not Yet Actioned

These were raised during review but left as open questions to decide on before finalizing:

- Whether to add an explicit **rollback step** (revert to snapshot on failure) as its own numbered step, rather than leaving the snapshot as an implicit fallback.
- Whether to reintroduce an **offline license activation / validation** step after version verification (was present in an earlier iteration, dropped in later revisions when scope was narrowed to Supervisor-only).
- Whether to add a **stakeholder notification** step (informing client/internal teams of the confirmed maintenance window).
- Whether to add a formal **sign-off / completion confirmation** step at the end of the MOP.
- Confirming whether the quoted 3–4 hour downtime estimate covers the entire Phase 2 (snapshot → mount → extract → upgrade) or just the `upgrade.sh` execution itself.

---

## Final Deliverables

- `FortiSIEM_Offline_Upgrade_Plan.docx` — client-shareable Word MOP, company-branded, two-phase structure, plain bold-text formatting (no colors/boxes).
- Email drafts (internal share, storage-clarification follow-up, client reply) — not sent, for user to send manually.
