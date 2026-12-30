# Changelog

## 2.0.0-alpha.33 — Remove groups

- Add **Usuń** to the Promotor group registry and the owner-bound `promotor_archive_group` MCP capability. Archiving hides and disables the group, removes it from collections and invalidates affected approvals. History, unrelated groups and Facebook membership remain unchanged; re-import does not restore archived groups.
- Verified release: 68/68 Node tests, 0 skipped or failed, actual Chromium/X11/noVNC, SQLite and profile restart, owner-bound MCP archive and HA Core update acceptance. [CI run](https://github.com/smarthomewithme/shwm-promotor/actions/runs/52664894678).
- Private image digest: sha256:9428efbec6d9901bf8dab37f1d5d9cb7cf4270d6784bdaa337fcd1c1e51cd19c; matching Core bundle receipt included.
- Back up alpha.32 before updating. Restart Core only when Unified Updates has installed the matching integration.

## 2.0.0-alpha.32 — Amazon short links and Cancel

- Accept owner-supplied official Amazon short links (link.amazon or amzn.to) in private Hunter drafts while retaining the exact underlying affiliate URL, ASIN and market, with clear affiliate disclosure. Short-link destination remains unverified until manually checked. Edit labels and short URLs through the UI or owner-bound MCP with revision checks.
- Cancel an unpublished, unscheduled local preparation batch with “Anuluj niewysłane posty” or the owner-bound MCP. Protect changed and unrelated Chromium tabs; preserve drafts, history, profile, settings, collections and SQLite schema 5. No automatic publication or claim of remote outcome.
- Verified release: 66/66 Node tests, 0 skipped or failed, including real synthetic Chromium short-link UI and cancellation tests, Chromium/noVNC, SQLite/profile backup and restoration, owner-bound MCP and HA Core update acceptance. [CI run](https://github.com/smarthomewithme/shwm-promotor/actions/runs/52620892442).
- Verified private image digest: sha256:46fd51f75c6378426bc78203f6643594712281f7a5aff12b5bb08b088599c4a5; matching Core bundle receipt included.
- Back up alpha.31 before updating. Restart Core only when Unified Updates has installed the matching integration.

## 2.0.0-alpha.31 — Native manual Hunter editors

- Dedicated owner-bound MCP and “Przygotuj edytory FB” fill up to four native Facebook group editors using exact, current-revision Hunter draft copy and regional affiliate links. The owner checks the draft and clicks native Publish manually.
- Respect existing assisted-editor setting, account/group verification, copy-only readiness, and protection of unfinished editors. No scheduling, automatic submission or approval changes. Group collections, draft history, profile and SQLite schema 5 retained.
- Verified release: 61/61 Node tests, including synthetic Chromium Hunter editor fixture, Chromium/noVNC, SQLite/profile restoration, HA Core integration and AwesomeVersion PASS. [CI run](https://github.com/smarthomewithme/shwm-promotor/actions/runs/52612342629).
- Verified private image digest: sha256:edf837e50f3f125913afa8f7ad37f3a0af6452811e301c2af1baecccebaefc12; matching Core bundle receipt included.
- Back up alpha.30 before updating. Restart Core only when Unified Updates has installed the matching integration.

## 2.0.0-alpha.30 — Hunter affiliate links and group collections

- Prepare private copy-only drafts with 1–12 exact regional affiliate links from Deal Hunter, default language/region selection or explicit groups, and copy-ready text.
- Create, edit, filter and bulk-select private group collections in the registry and target picker; export/import and dynamic MCP access. Group identity, permissions and existing publication scope remain unchanged.
- Manual publisher remains paused; no automatic publication or approval bypass.
- Verified release: 59/59 Node tests, Chromium/noVNC, SQLite/profile restoration, HA Core integration and AwesomeVersion PASS. [CI run](https://github.com/smarthomewithme/shwm-promotor/actions/runs/52607178423).
- Verified private image digest: sha256:d6dd9cd8f0e8a5780d68e9557fe3a2b5e18da09034c9153d8a6ece23524b6be5; matching Core bundle receipt included.
- Back up alpha.29 before updating. Restart Core only when Unified Updates has installed the matching integration.

## 2.0.0-alpha.29 — Private candidate preparation

- Add candidate_list, candidate_get and candidate_select through the existing dynamic MCP bridge; selection remains private and never approves or publishes.
- Preserve legacy intake, permissions, paused worker and Native Approval HOLD.
- Verified private image digest: sha256:5360b66005809e574cccbb78a3b5d072dc1d16d117370c38dc7f53fdff6a9004; matching Core bundle receipt included.
- Back up alpha.28 before updating. Restart Core only when Unified Updates has installed the matching integration.


## 2.0.0-alpha.28 — Native Approval (disabled until separately configured)

- Dedicated owner-bound HA MCP tools for manual offer approve/revoke, isolated from the dynamic dispatcher.
- Optional delegated credential and pinned endpoint; leave both unset for native card acceptance. No changes to the production Deal Hunter or paused publisher.
- Linux and private release: 55/55 Node tests, HA fixture, Chromium/noVNC, SQLite/profile restoration and Unified Updates PASS. Actual ChatGPT Allow/Deny still pending.
- Back up alpha.27 and restart HA Core only after the matching integration update is ready. Do not select Always allow for approval tools.

## 2.0.0-alpha.27 — Unified Updates timer fix

- Mark the integration synchronization timer as an event-loop callback to prevent background-task creation from an executor thread.
- Regression: 52/52 Node tests and Core update acceptance fixture PASS. Live Core timer acceptance remains pending.
- Preserve existing offer permissions, manual transport and paused publisher. Back up alpha.26 before updating; restart HA Core only when the matching Core update is ready.

## 2.0.0-alpha.26 — ChatGPT-first scoped deal reads

- Add optional scope=all to list/get approved offers through existing MCP, with manual Amazon ASIN support and exact affiliate links.
- Validate product identities, URLs and presentation permissions; preserve null prices and legacy reads. Expanded offers cannot enter the group publishing path.
- No approve/revoke changes; owner approval remains in Deal Hunter. Publisher stays paused.
- Full Linux regression: 52/52. Matching Core integration is supplied by Unified Updates; restart HA Core when prompted. Back up alpha.25 before installation.

## 2.0.0-alpha.25 — Manual Offer Intake

- Add separate intake settings and five dynamic MCP tools through the existing Promotor bridge.
- Report rejected writes as MCP errors and preserve safe SKU diagnostics. Deal approval and revocation remain in the Deal Hunter admin panel.
- Verify Linux/Chromium/noVNC, SQLite and profile restore. Back up alpha.24 before installation and restart HA Core when prompted.
- Manual intake is opt-in. The publisher remains paused.

## 2.0.0-alpha.24 — Publisher Engine Readiness

- Prepare a transport-neutral publisher engine, with sequential approved campaigns, durable attempts and evidence-only reconciliation in isolated tests.
- Stop on uncertain results or expired execution windows; allow disarming and manual fallback. Production automatic transport remains blocked.
- Support stable SemVer in Unified Updates while retaining downgrade and checksum checks.
- Verify stopped-volume SQLite and Chromium profile backup and restore in isolated tests. Back up the add-on before updating; restart HA Core when prompted.

## 2.0.0-alpha.23 — Manual campaign completion

- Record owner-reported outcomes for all groups of an unscheduled assisted campaign in one confirmation.
- Preserve history and the completion report across restarts; prevent duplicate promotion and keep uncertain outcomes UNKNOWN.
- Include reported results in daily limits, group intervals and authorized repeat checks. Do not invent publication times.
- Keep manual submission and existing browser closure safeguards. Unified Updates supplies the matching Core integration; restart HA Core when prompted.

## 2.0.0-alpha.22 — Prepare before approval

- Prepare up to four selected Chromium cards with descriptions, links and photos before one owner approval.
- Protect manual editor changes; retry an individual card after manually discarding its previous contents.
- Reuse verified cards after one approval creates the schedule. The owner submits each post manually.
- Unified Updates supplies the matching Core integration. Restart HA Core when prompted.

## 2.0.0-alpha.21 — One-approval campaign

- Approve the reviewed materials and times for up to four groups in one step.
- Prepare the next due editor and pause preparation when needed. The owner submits each post in Facebook.
- Review overdue slot shifts before applying them and retain the final report by group.
- Unified Updates supplies the matching Core integration. Restart HA Core when prompted.

## 2.0.0-alpha.20 — Reliable Multi-Tab preparation

- Prepare up to four tabs with independent progress and retry individual failed cards.
- Run test campaigns from draft materials without scheduling or authorizing publication.
- Preview test tabs directly and retain publication safeguards for archived alpha.19 test items.
- Unified Updates supplies the matching Core integration. Restart HA Core when prompted.

## 2.0.0-alpha.19 — Multi-Tab Campaign & Approval

- Prepare up to four tabs from the existing queue with one profile.
- Approve prepared posts individually or as a batch. Submit manually in Facebook.
- Record pending moderation links and archive test campaigns without deleting queue history.
- Unified Updates supplies the matching Core integration. Restart HA Core when prompted.

## 2.0.0-alpha.18 — Composer Detection Fix

- Recognize nested containers of the same composer while rejecting independent composers.
- Log only structural counts and relationships. Owner-only submission remains in place.
- Unified Updates supplies the matching Core integration. Restart HA Core when prompted.

## 2.0.0-alpha.17 — Assisted Editor & Chromium Shutdown Fix

- Recognize a unique Lexical composer input and report the specific verification failure.
- Keep owner-only submission and protect unsaved content and ongoing publication attempts.
- Improve Chromium shutdown and the diagnostics for requested stops and unexpected disconnections.
- Unified Updates delivers the matching Core integration. Restart HA Core when prompted.

## 2.0.0-alpha.16 — Direct Group Navigation & Editor Workflow

- Open registered groups directly and separate composer opening from preparation of approved content.
- Allow closing Chromium with empty Messenger boxes while protecting unsaved content and ongoing attempts.
- Keep existing data, options and profile. Automatic publication remains blocked; live editor acceptance is pending.
- Unified Updates delivers the matching Core integration; restart Core manually when prompted.

## 2.0.0-alpha.15 — On-Demand Chromium

- Start or stop the existing Chromium session through owner-authorized MCP.
- Protect open editors and ongoing manual publication attempts from a requested stop.
- Keep optional autostart, the current profile and all existing data. Automatic publication remains blocked.
- Update the Core integration through Unified Updates, then restart HA Core when prompted.

## 2.0.0-alpha.14 — Chromium Autostart

- Add optional `chromium_autostart: true` to start the existing isolated Chromium profile when Promotor starts. Disabled by default; manual start and stop remain available.
- Preserve existing profile protection and diagnostics. Startup failure does not stop the HTTP service or trigger automatic retries.
- Keep publication execution blocked, Assisted Editor independent, SQLite schema 5 and existing data. Unified Updates verifies the matching Core bundle.

## 2.0.0-alpha.13 — Assisted Editor & Publisher Recovery

- Add optional assisted preparation of an approved post and photos in Chromium; the owner reviews and clicks Publish. Disabled by default; live editor acceptance and platform authorization remain pending.
- Preserve the direct publisher contract for future authorized transport. Automatic execution remains blocked.
- Record manual attempts and owner-reported outcomes in the existing queue and history; add authorized rescheduling of conflicting future slots.
- Preserve SQLite schema 5, drafts, profile and integrations. Unified Updates verifies the matching Core bundle; restart HA Core manually when prompted.

## 2.0.0-alpha.12 — Native Photo Bridge Verified Azure Host

- Accept the single Azure Blob hostname confirmed by production attachment diagnostics. Existing download safeguards apply.
- Update Core through Unified Updates. Restart Home Assistant Core manually when prompted.

## 2.0.0-alpha.11 — Native Photo Bridge Host Diagnosis

- For an unsupported attachment source, the owner-only diagnostic returns its sanitized hostname. The source stays blocked and the draft stays unchanged.
- Update the Core integration automatically from alpha.10 via Unified Updates. Restart Home Assistant Core manually when prompted.

## 2.0.0-alpha.10 — Native Photo Bridge & Unified Updates

- Add a dedicated ChatGPT attachment tool with a diagnostic mode that does not modify drafts.
- Install the matching HA Core integration once. Future supported alpha releases synchronize verified integration files. Restart HA Core manually to load new files.
- Keep SQLite schema 5, stored drafts, Chromium profile and Deal Hunter configuration. Worker remains paused and execution stays disabled.

## 2.0.0-alpha.9 — Media & Photo Bridge

- Upload and reorder original JPEG, PNG and WebP attachments. Use shared or language-specific photo sets, or import the WordPress featured image.
- Bind ordered photos to editorial approval, manual authorization and publication history. The worker stays paused and automatic execution remains disabled.
- Back up the full app volume before the SQLite 4 to 5 migration. Update the existing Core integration for native MCP files.

## 2.0.0-alpha.8 — Deal Hunter Integration

- Prepare promotions from explicitly approved Deal Hunter offers in the existing editor and schedule.
- Preserve confirmed SKU and price data and the original affiliate link. A missing target market blocks deal targeting.
- The read-only integration requires a separately deployed Deal Hunter contract. The amd64 update keeps existing data and execution locks.

## 2.0.0-alpha.7 — Content & Session Completion

- Optional AI copy generation, local Facebook session diagnostics and publication history.
- Explicit approval for repeat promotions. Existing data and execution locks are preserved.
- The generator uses up to 6,500 characters of cleaned article content.

## 2.0.0-alpha.6 — Scheduling & UX Fix

- Show ten groups per page and hide cancelled promotions by default.
- Select a confirmed Facebook account and enter a local date and time with daylight-saving disambiguation. Schedule suggestions show group names and validation appears beside the form.
- Return article excerpts in the MCP chunk field while preserving version and offset checks.
- In-place amd64 update keeps SQLite schema 4 and existing app data. The worker stays paused and automatic execution remains disabled.

## 2.0.0-alpha.5 — Scheduling, Moderation & History

- Publication calendar, durable scheduling, approval of the exact scope, and manual outcomes with evidence.
- Promotion list improvements and paginated article reads through the existing Home Assistant MCP integration.
- In-place amd64 update. SQLite migrates to schema 4. Current groups, drafts, token and Chromium profile retain their existing storage. Worker stays paused and automatic execution remains disabled.

## 2.0.0-alpha.4 — MCP Authentication Hotfix

- Load the editorial token from Supervisor's restricted options file before the app drops privileges.
- Keep the existing app data, token and Chromium profile. Worker stays paused and publication execution remains disabled.
- Maintenance release for MCP & Multilingual Copy. Scheduling, Moderation & History remains a separate planned stage.

## 2.0.0-alpha.3 — MCP & Multilingual Copy

- Per-group multilingual promotion drafts, a manual editor, and localized article links when available and allowed.
- Editorial review, duplicate protection and revision checks. Approval does not schedule or publish posts.
- Companion integration for the existing Home Assistant MCP. This amd64 update keeps the existing app and data volume and migrates SQLite to schema 3.

## 2.0.0-alpha.2.1 — UX Refinement

- Responsive light and dark interface with a compact WordPress article preview.
- Group filters, selection across filters, and a side editor for the group registry.
- In-place amd64 update for the existing Promotor installation.

## 2.0.0-alpha.2 — Groups & Content

- Facebook group registry and internal SHWM policy, with JSON preview, import and export.
- Read-only WordPress article selection and saved working selections.
- Account confirmation in Diagnostics. The publication history starts empty.

## 2.0.0-alpha.1 — Core Recovery

- First amd64 test release of the standalone Promotor app.
- Admin-only Home Assistant Ingress, Chromium and noVNC, and a persistent browser profile.
- Manual session handling with publication execution disabled.
