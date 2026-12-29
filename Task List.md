# Cloud Mounter Applet Task List

This document tracks the current work-item checklist. Work through the
v0.5.6 release is archived in `docs/archive/` (see "Archive and open items carried
forward" below). Detailed execution evidence, manual test notes, command output
summaries, and completion commentary are kept in `Task List Completion Notes.md`.

**Execution environment:** VS Code with Codex

This list implements `Requirements and Specifications.md`. The approved source
description is `Applet Description.md`.

Repository-wide working guidance is maintained in [AGENTS.md](AGENTS.md).

## Archive and open items carried forward

Completed history is archived, unchanged, under `docs/archive/`:

- v0.5.3: [task list](docs/archive/task-list-through-v0.5.3.md), [completion notes](docs/archive/task-list-completion-notes-through-v0.5.3.md)
- v0.5.4-pre: [task list](docs/archive/task-list-through-v0.5.4-pre.md), [completion notes](docs/archive/task-list-completion-notes-through-v0.5.4-pre.md)
- v0.5.4: [task list](docs/archive/task-list-through-v0.5.4.md), [completion notes](docs/archive/task-list-completion-notes-through-v0.5.4.md)
- v0.5.6: [task list](docs/archive/task-list-through-v0.5.6.md), [completion notes](docs/archive/task-list-completion-notes-through-v0.5.6.md)

Items below were still `[ ]` when archived and are copied verbatim, grouped by
original section. The archived copy is historical; triage each as `[x]`, `[o]`
(with a reference to its authoritative task) or keep it open.

### From: SFTP Provider Extension — September 29, 2026

- [ ] Update dependency/setup guidance and release metadata for delivered SFTP support and verified limitations before release.

### From: Teams (SharePoint library) implementation plan — October 1, 2026

- [ ] Installed Teams checks: isolated network loss/recovery, private/shared-channel site, consent/auth failure diagnostics, Flatpak host checks.
- [ ] Teams OAuth tenant-consent failure feedback and Flatpak host-browser/credential access.
- [ ] Optional: tenant-wide site/library browsing without a pasted library URL.

### From: Sleep, mountpoint and pending-count work — October 2, 2026

- [ ] Corporate OneDrive: determine how local directories appeared while the share was unmounted; keep any moved-aside copy.
- [ ] Controlled sleep/wake check on the installed applet (busy mount stays usable; clean mount restores without repeated Repair).
- [ ] Verify a non-empty mountpoint is blocked by direct systemd start; repeat in the packaged Flatpak.
- [ ] Offline mirror pending-change counts: reliable count during active manual/scheduled runs, falling to zero only after a fresh completed check.
- [ ] Verify Online queue and mirror counts on disposable data (Preview, Sync Now, scheduled, interruption, errors, Flatpak) plus an installed-popup visual check.

### From: Reorder audit, Google Drive and popup state — October 3–5, 2026

- [ ] Reauthenticate the personal OneDrive Online connection in a fresh cache and confirm its drive differs from the University drive.
- [ ] With Cisco VPN connected, read-only check the saved `corporate_smb` SMB remote and its VPN assignment.
- [ ] Google Drive 403 quota errors: disable preload and use a private OAuth client ID, then check for recurrence.
- [ ] Google OAuth client ID authentication fails with a parsing/unexpected-field error; diagnose.
- [ ] Create or verify a Google Desktop OAuth client and issue a fresh token for it; never reuse the shared-client token.
- [ ] Persistent popup startup state: installed lifecycle and reboot verification across logout/login for the three Corporate connections.

### From: Release build workflow follow-up — October 13, 2026

- [ ] Verify the new hosted promotion workflow with the next approved immutable release; do not rebuild 0.5.3 to test it.

# 0.5.5 Release

### Scope review — October 20, 2026

- [x] Review AGENTS.md, the 0.5.5 sections and `Push Buttons.md`; preserve
  operator edits and establish the execution order below. Evidence is in
  Task List Completion Notes.md, “0.5.5 scope review”.
- [x] Phase 1: complete the legacy abraunegg removal checklist below, including
  safe retirement of proven app-owned units and explicit unsupported profiles.
- [x] Phase 2: complete GUI source cleanup and scoped native acceptance from
  `Push Buttons.md`. October 22: remaining retired-profile regression transfers
  to package-upgrade acceptance; whole-root cloud limits are recorded below.
  Broader validation remains in its backlog; final-package checks are separate.
- [ ] Phase 3: prepare COSMIC Flatpak submission from the accepted 0.5.5 source,
  refresh candidate/permission evidence and hand off operator-authored submission.
  October 22 clarification: the COSMIC repository PR comes later; prioritize
  the 0.5.5 GitHub release and Debian/Flatpak artifacts first.

Execution order is removal, GUI cleanup, then submission; section placement
retains the existing planning record. The validation/expansion backlog remains
deferred unless changed behavior or a related defect makes an item necessary.
Published 0.5.4 history remains unchanged. Reuse passing checks only where their
inputs and acceptance scope remain applicable; new removal/GUI behavior needs
focused tests and the final gate. Installed/package acceptance stays separate.

### Open items carried forward from v0.5.6

See [the verbatim carry-forward entries](Task%20List%20Carry%20Forward.md#open-items-carried-forward-from-v056) for the full scope.

- [ ] Repeat package-specific upgrade acceptance before claiming Debian or Flatpak removal-release support. No Debian or Flatpak package was built or installed in this phase. Include the retained retired-profile missing-service regression in this same disposable upgrade check: absent retired unit must not cause recurring refresh warnings, while the unsupported row remains visible and its data preserved.
- [ ] October 22 Box Offline initial Preview failure: operator reopened the saved connection, Preview failed (recalled exit status 7), and retry was unavailable. Diagnosis and source repair are complete: the recovery directory lacked an exclusion. Only installed whole-root retry remains open; the completed subfolder Preview/Sync and recovery-copy checks are recorded below.
- [ ] SharePoint whole-library installed acceptance remains separate: use a suitable small library or record an explicit limit. Archive-subfolder success does not establish whole-library acceptance.
- [ ] October 22 0.5.5 release preparation started: finalize source review and release metadata, freeze approved application/packaging commits and update the old Flatpak pin before the single release build. Use the combined package checklist in `docs/engineering/cosmic-submission-audit.md`; install/upgrade acceptance, tag and publication remain separate. COSMIC repository PR later.
- [ ] Test active-transfer sleep faults, or retain explicit coverage limits. October 24: idle VM suspend/wake feasibility failed before transfer testing (graphics blockage, then no observed timed/key wake); VM recovered. Active- transfer sleep remains blocked, with no applet cause established. Preserve detailed failure/recovery chronology in completion notes. New feasible experiment: host 8.4.5 emits ICH9-LPC.disable_s3=1 for q35+pve1. Back up configuration and cleanly shut down before enabling S3 explicitly; cold-boot and check for guest deep sleep before another idle test. Operator reports stopped, follows S3-enable/start guidance; guest now shows s2idle [deep]. Idle S3 suspend/wake verification is next; no pass yet. Subsequent guest-agent suspend request could not be delivered; QEMU reports running and SPICE output inactive. Recover and inspect previous-boot sleep logs before another suspend or display/firmware change; S3 entry unconfirmed. Previous-boot systemd log now shows suspend returned and service finished successfully (14:13:31–14:14:23). Kernel sleep mode and graphics/session recovery still need diagnosis; no active-transfer sleep acceptance yet. Kernel now confirms suspend entry (deep), waking from S3, low-level resume complete and suspend exit. Desktop/SPICE recovery remains unsuccessful; inspect unfiltered resume warning/trace before another configuration change. Unfiltered log shows an unchecked MSR write during CPU-state restoration, followed by CPUs/devices returning and suspend exit. The warning does not establish the cause of the inactive display; host CPU/QEMU compatibility remains to be checked before another idle experiment. Host confirmed Ryzen 9 5900XT and pve-qemu-kvm 9.2.0-7. Temporary x86-64-v2-AES CPU experiment caused desktop application launching to fail; logout/reboot controls remained available. Operator reports restoring cpu: host. Subsequent diagnostics found guest networking disabled and no routes; enabling networking restored reported operation. Cause of the disabled networking and its relationship to application launching remain unconfirmed. Active-transfer sleep acceptance remains outstanding.
- [ ] Prepare the actual COSMIC repository submission after the planned 0.5.5 changes; operator authors and acknowledges the contribution. Obtain maintainer decisions on host execution/dependencies and runtime/portal compatibility.
- [ ] Extend installed Flatpak coverage beyond the accepted 0.5.5 UI/Online and manual business OneDrive mirror/deletion/recovery smoke: provider-specific setup/browser consent, portal-grant persistence, generated host service/timer behavior, and clean-profile mount/mirror/VPN/uninstall combinations. The final October 22 scheduled-worker check was skipped; October 24 personal OneDrive scheduled download/upload passed on the final x86_64 Flatpak (see pre-submission acceptance above). Reuse tests at their recorded scope; local prototypes are separate evidence.
- [ ] After COSMIC repository acceptance, check Store discovery, installation, updates and removal from that channel. GitHub bundle availability and its installed smoke checks do not establish COSMIC Store acceptance.
- [ ] If later needed, broaden installed SFTP error-notice checks to host-key, unreadable-file, permission, agent, and timeout variants, and live-check a VPN-bound SFTP connection. Direct protocol and automated classifier tests already cover these errors; they are not repeat gates for the native release.
- [ ] Broaden Google Drive `--fast-list` testing to a larger ordinary drive and shared drive, including API/rate-limit behavior; repeat cloud cold-cache preload trials without reading or changing file contents. Root-first browsing improvement already passed natively; selectable shallow-depth scopes remain deliberately out of scope.
- [ ] Live-check Box and SMB preload on suitable cloud/LAN shares, and shared cancellation on OneDrive (onedriver), Box, SMB, and Google Drive's RC refresh when suitable active-preload shares are available.
- [ ] Extend native/Flatpak Settings/editor visual coverage to alternate scaling, long lists, long or localized titles/labels, all-window keyboard/focus behavior, editor-save edge cases and background status updates. Native Return/Tab/focus, light/dark appearance at usual scaling, shared Save confirmations and scoped packaged Settings/editor smoke already passed. OneDrive rclone Offline setup exists; new/existing-remote verification has native acceptance.
- [ ] Exercise the full Cisco/NetworkManager password/MFA, concurrent-request, and rejected-credential path with a real VPN profile; add the separately planned waiting/Cancel/Retry UI before accepting that extended workflow. Include a VPN-bound SFTP connection when that combination is available.
- [ ] Broaden the shipped rclone OneDrive Offline mirror's testing: very large trees, shared-with-me and SharePoint-backed libraries, personal vault, Graph throttling (HTTP 429) and retry behavior, Office-document metadata changes, and tenant conditional-access/consent policies. These scenarios do not imply additional supported target types; review support boundaries before testing.
- [ ] Evaluate whether a debounced local-change trigger (starting one scheduled bisync after local edits) is worth a separate watcher, since scheduled polling replaces abraunegg's immediate local upload. Measure CPU/power first; do not add a second writer to a mirror.
- [ ] Exercise repeated logind/inhibitor and native/Flatpak lid/menu suspend fault cases, then investigate the separately reported onedriver (OneDrive Online) sleep hang with journal evidence. Reuse normal/idle sleep observations only at their recorded scope; see the [historical acceptance map](docs/engineering/release-054-acceptance-audit.md) and [archived execution notes](docs/archive/task-list-completion-notes-through-v0.5.4.md). Those observations do not establish active-transfer or repeated fault handling.


# Cloud Mounter Applet Future Task List

Items that will be activated at some time in the future.

## Google Drive native-document configuration

Planned October 24, 2026; implementation and mode scope are not yet agreed.

- [ ] Update Google Drive configuration with a choice of how Google-native
  documents are displayed: Microsoft Office formats (DOCX/XLSX/PPTX),
  OpenOffice/LibreOffice OpenDocument formats (ODT/ODS/ODP), or browser links.
- [ ] Discuss whether these options apply to Online mount, Offline mirror, or
  both before implementation. Current Offline mirror exclusions remain in place
  until that scope is agreed; display/export choices do not imply import or
  native-document editing support.

## Future Tasks depending on Pop!_OS or COSMIC desktop upgrades

- [ ] 25.08 is still maintained, but it is no longer the newest Freedesktop branch. Freedesktop 26.08 was released September 1, 2026;
- [ ] Remove every `flatpak document-info` invocation after the minimum
  supported Pop!_OS release provides Documents portal v5 or newer.
  - Verify the supported host exposes sandbox-enabled `GetHostPaths` and repeat
    the native and installed-Flatpak folder-selection tests before removing the
    portal-v4 fallback.
  - Remove the fallback executable path, parser, permission rationale, tests,
    translations, and inventory entry; retain focused portal D-Bus coverage.
- [ ] Remove the OpenConnect-only `nm-applet` dependency after COSMIC provides a
  complete NetworkManager OpenConnect authentication experience.
  - Do not use a COSMIC or Pop!_OS version number alone as the gate. Verify that
    applet-initiated NetworkManager D-Bus activation opens every gateway-defined
    field, including username, password, and second-factor method, completes
    phone authentication, displays gateway messages, and leaves no stale generic
    single-field prompt.
  - Exercise cancellation, rejected or expired second factor, timeout,
    reconnect, logout/login, and competing-agent behavior from both the native
    package and installed Flatpak.
  - Keep the host NetworkManager OpenConnect plugin and authentication dialog;
    remove only the `nm-applet` workaround when COSMIC's agent reliably handles
    NetworkManager's secret request and authentication UI.
  - Remove OpenConnect-specific `nm-applet` session-bus detection, missing-agent
    errors, package/startup/autostart guidance, tests, translations, and README
    instructions. Do not remove or modify a user's autostart file automatically.
  - Retest non-OpenConnect VPN profiles and prove they remain independent of
    either authentication-agent implementation.

- [ ] Remove the Ubuntu 22.04 matrix entries no later than GitHub's scheduled
  runner retirement on April 17, 2027.

## Future Tasks for project cleanup

Start this section only after the Flatpak D-Bus host-integration migration,
including Tasks (5) and (6), inventory closure, rebuilt-Flatpak installation,
and live acceptance, is complete. Until then, continue using `Task List.md` as
the active implementation and verification record.

- [ ] Make `Applet Description.md` and `Requirements and Specifications.md`
  self-contained descriptions of the accepted product and final architecture.
  - Move every durable behavior, safety boundary, migration rule, and acceptance
    criterion that exists only in the task list into the appropriate source
    document.
  - Replace references that delegate required behavior to `Task List.md` with
    the actual requirement or a stable supporting document.
- [ ] Separate current supported scope from future and acceptance-pending scope.
  - October 15 progress: the status matrix now lives only in `Applet Description.md`;
    the specification carries no status, date, release or "planned" wording.
  - Add a concise status matrix for implemented, pending live validation, and
    future providers and features, including SFTP, SharePoint, Flatpak, and VPN
    authentication.
  - Remove obsolete `planned`, version-specific, or conditional wording after
    the corresponding decision and acceptance gate has closed.
- [ ] Reconcile the documentation with the final implementation.
  - Audit the applet description, requirements, README, Flatpak packaging guide,
    manifest rationale, `docs/engineering/flatpak-host-command-inventory.md`, configuration model, translations,
    and tests for contradictions or stale command paths.
  - Ensure the final host-command and permission descriptions agree with the
    closed inventory and contain no removed Cisco, `nmcli`, `systemctl`, journal,
    shell-wrapper, `abraunegg/onedrive` or WebKit authentication-helper behavior.
  - Resolve every remaining permitted architecture alternative, or clearly mark
    it as an intentional supported variation with equivalent acceptance tests.
- [ ] Restore clear document roles without discarding history.
  - Keep `Applet Description.md` as the product source of truth and
    `Requirements and Specifications.md` as its testable technical translation.
  - Keep the active task list concise and actionable; move completed chronology,
    failures, decisions, and validation evidence to
    `Task List Completion Notes.md` rather than deleting it.
  - Add requirement-to-test traceability for safety-critical mount, mirror,
    systemd, portal, VPN, and Flatpak behaviors.
- [ ] Validate the cleanup with link/anchor checks, Markdown and diff checks, a
  stale-term scan, and a final human review confirming that the applet could be
  rebuilt with equivalent user-visible behavior and security boundaries without
  treating the task list as a design specification.
