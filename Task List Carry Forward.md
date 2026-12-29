# Cloud Mounter Applet Task List — Carry-Forward Detail

Extended, verbatim text of the items carried forward from the archived task lists
(through v0.5.3), as they stood on October 15, 2026, including triaged `[x]` and `[o]`
entries and their evidence. The condensed open items live in the
[Task List](Task%20List.md) under "Archive and open items carried forward"; that
list is authoritative for status. Read this file only for the full wording of an
item. The checkboxes here are not maintained.

---

Completed history is archived, unchanged, under `docs/archive/`:

- v0.5.3: [task list](docs/archive/task-list-through-v0.5.3.md), [completion notes](docs/archive/task-list-completion-notes-through-v0.5.3.md)
- v0.5.4-pre: [task list](docs/archive/task-list-through-v0.5.4-pre.md), [completion notes](docs/archive/task-list-completion-notes-through-v0.5.4-pre.md)

Items below were still `[ ]` when archived and are copied verbatim, grouped by
original section. The archived copy is historical; triage each as `[x]`, `[o]`
(with a reference to its authoritative task) or keep it open.

### From: Version 0.3 COSMIC Flatpak Repository Publication

_Subsection: COSMIC Repository Submission_

- [o] Open a focused pull request containing the manifest and required
  packaging files, with links to the source repository, MIT license, tagged
  source, build instructions, AppStream metadata, and screenshots.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": prepare the COSMIC review description and obtain the packaging submission approval); no submission has been made.

- [o] In the pull request, call out the host-integration architecture and all
  permissions rather than relying on reviewers to infer them from `finish-args`.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": prepare the COSMIC review description and obtain the packaging submission approval); no submission has been made.

- [o] Complete the repository pull-request checklist: disclose AI-generated or
  AI-assisted code in commit messages, understand and be able to explain every
  submitted change, accurately describe and test the change, and certify it
  under the Developer Certificate of Origin.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": prepare the COSMIC review description and obtain the packaging submission approval); no submission has been made.

- [o] Address repository CI and maintainer review, updating the source tag/hash
  when a packaging fix requires a new application release.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": prepare the COSMIC review description and obtain the packaging submission approval); no submission has been made.

_Subsection: Community Review_

- [o] Ask in the COSMIC App Developer/Mattermost channel for architecture review
  before submission if repository maintainers have not already answered the
  host-integration questions.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": confirm maintainer expectations and prepare the COSMIC review description).

- [o] Include the applet name, source URL, proposed manifest/PR URL,
  screenshots, `com.system76.CosmicApplet` AppStream classification, and a
  concise explanation of the required host integration.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": confirm maintainer expectations and prepare the COSMIC review description).

- [o] Ask specifically whether the applet belongs in `cosmic-flatpak`, Flathub,
  or native distribution packaging; the repository currently directs ordinary
  COSMIC applications to try Flathub first and reserves this repository for
  applets and software unsuitable for Flathub.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Consolidated Flatpak acceptance and release": confirm maintainer expectations and prepare the COSMIC review description).

### From: VPN Authentication Wait and Sleep Cleanup

- [o] A: Add dedicated waiting/progress, Cancel and Retry UI (existing mount
  control remains the retry action). Add explicit authentication-rejection UI.
  Duplicate of the Future item in "Post-0.5.4 validation and expansion backlog" ("add the separately planned waiting/Cancel/Retry UI"); tracked there.

### From: SFTP Provider Extension — September 29, 2026

_Subsection: Verification and delivery_

- [ ] Update dependency/setup guidance and release metadata to describe
  delivered SFTP support and any verified limitations before release.

### From: Teams (SharePoint library) implementation plan — October 1, 2026

_Subsection: Identity and first usable Online mount_

- [ ] Check a full installed mount through a Teams-only lost/recovered network
  event if it can be isolated from other active connections. Check a separate
  private/shared-channel site if one is available and record tenant permission
  limits. Test additional installed authentication/consent diagnostics only
  with disposable credentials or a safe simulated failure. Run packaged-host
  checks in Flatpak when its public distribution path exists; do not repeat
  passed assessment-library checks unless a failure or code change warrants it.

_Subsection: Optional usability follow-up_

- [ ] Check Teams OAuth tenant-consent/authorization failure feedback with a
  disposable account or safely simulated provider response. Check Flatpak
  host-browser and credential access when the public package path exists.

- [ ] Optionally add tenant-wide site/library browsing without a pasted library
  URL. Keep URL-guided discovery and manual remote selection as fallbacks.

_Subsection: Corporate OneDrive reset and sleep incidents — October 2, 2026_

- [ ] Determine how local directories appeared while the share was unmounted.
  Preserve any moved-aside copy if it still exists; do not unmount the currently
  working share merely to recreate this older incident.

- [ ] Install/reload the updated applet and perform one controlled sleep/wake
  check when the active OneDrive mount can be interrupted safely. Verify that
  a busy mount remains usable after wake, and that a clean mount stops and
  restores according to the saved setting without repeated Repair clicks.

_Subsection: All Online engines: empty mountpoint preflight — October 2, 2026_

- [ ] Verify a disposable non-empty target is blocked by a direct systemd
  start. Repeat the host-command check for the packaged Flatpak when that
  installation is available.

_Subsection: Per-connection pending-change count — October 2, 2026_

- [ ] Implement Offline mirror counts for supported engines. Use a bounded
  read-only preview/status check while idle, avoid concurrent bisync preview
  during a run, report confirmed per-run progress for manual and scheduled
  sync, and refresh the scoped count after completion. Include uploads,
  downloads, deletions, and conflicts; show age/unknown when the result is
  stale or incomplete. Use `--display-sync-status` for abraunegg/onedrive
  where available; defer Teams mirrors until their release gate passes.
  - [x] Add read-only OneDrive mirror status parsing and bounded idle bisync
    change checks for rclone mirrors. A disposable initial bisync dry run
    confirmed its output shape; status parsers have focused tests.
  - [x] Read the current scheduled bisync invocation's journal without taking
    its lock. Show a decreasing estimate only after both change summaries and
    completed file operations are reported; never infer zero before bisync
    reports success. Unknown or truncated logs use the active/inactive marker.
  - [ ] Add a reliable count during active manual and scheduled mirror runs,
    then verify that it falls to zero only after a fresh completed check.
    Manual Sync Now still has no streaming progress source. A running timer
    suppresses automatic bisync preview to avoid lock interference, so its
    idle baseline remains unknown until a safe check is available.

- [ ] Verify with disposable data that rclone Online queue counts decrease to
  zero after upload; mirror counts update through Preview, Sync Now, scheduled
  sync, new changes, interruption, and recovery. Cover errors/stale values,
  slow providers, native and available Flatpak builds, and a user-guided
  installed-popup visual check. Update the displayed-count wording if live
  evidence shows an engine exposes only an estimate. The native build was
  installed with `just install-user`; the panel has not been reloaded for a
  visual check, and no work connection was mounted for this feature test.

_Subsection: Reorder Connections. - October 3, 2026_

- [x] Live-verify the Reorder window opens from General Settings, dropdown
  changes reorder the main applet popup list, and changes persist across applet
  restarts.
  Evidence: the user accepted the installed compact Reorder window (completion notes archive, v0.5.0 preparation, "The user accepted the installed compact Reorder window"); storage-backed reorder persistence tests exist. Marked complete by triage; reopen if restart persistence was never checked live.

_Subsection: Reorder recovery audit and account verification — October 3, 2026_

- [ ] Reauthenticate the personal `user_name OneDrive` online connection in an
  isolated fresh cache, verify its drive differs from the University drive,
  then restore startup only if the user wants it. Preserve the old work-account
  cache until the corrected mount is accepted.

- [ ] With Cisco VPN connected, run a read-only access check for the saved
  `corporate_smb` SMB remote and confirm the VPN assignment in the installed editor.

_Subsection: Corporate Google Drive unmount incident — October 3, 2026_

- [ ] Resolve separate Google Drive 403 request-quota errors. `corporate_gdrive` has
  no custom OAuth client ID, so it uses rclone's shared client. Google Drive
  preload is enabled for 60 seconds with an unbounded recursive directory
  refresh, which may add a burst of requests. Temporarily disable Google Drive
  preload and configure a private client ID for the remote; then check whether
  listing errors recur. These errors did not cause the busy unmount.

_Subsection: Google OAuth client ID for Google Drive — October 3, 2026_

- [ ] I created an OAuth client ID and secret, but authentication fails. It
  reported something like a parsing error and an unexpected field.

- [ ] Create or verify a Google Desktop OAuth client with Drive API access and
  the intended account allowed by the consent-screen audience, then complete a
  fresh browser authorization that issues a new token for that client. Do not
  pair new client credentials with the token issued to rclone's shared client.

_Subsection: Persistent popup startup state — October 5, 2026_

- [ ] Add focused tests for rclone and onedriver Online persistence, Offline
  schedule persistence, new-connection defaults, unit/config reconciliation,
  and sleep/wake not changing the popup intent. Run formatting, locked tests,
  build, clippy, then install and verify the three affected Corporate connections
  across a controlled logout/login or reboot. Automated persistence/rollback
  tests pass; the full locked suite passes with 285 tests and seven explicitly
  ignored live/integration tests. Locked build, all-target/all-feature clippy,
  formatting, and whitespace checks pass. Installed lifecycle and reboot
  verification remain.

### From: Flatpak D-Bus host-integration migration — Started October 7, 2026

- [o] Complete every remaining D-Bus-replaceable inventory item.
  Only child (6) remained open; transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) (Task (6) final OpenConnect acceptance). Child (1) is deferred to the Future list item on `flatpak document-info`.
  - [o] (1) Retain the version-gated host `flatpak document-info <path>`
    fallback until the supported Documents portal provides the required D-Bus
    API.
    - [x] Add validated D-Bus resolution: use sandbox-enabled `GetHostPaths` on
      Documents portal v5+, and `Info` for native execution. Direct and
      app-scoped portal IDs, NUL-terminated byte paths, absolute-path checks,
      and a read-only live portal lookup have focused coverage. Standard
      `org.freedesktop.portal.*` access requires no extra Flatpak permission.
    - [o] Remove the narrowly version-gated host-command fallback after the
      Flatpak can require Documents portal v5. Pop!_OS currently exposes v4;
      `Info` and `Lookup` are forbidden inside sandboxes and `GetHostPaths` is
      unavailable, so removing the fallback now would break folder selection.
  - [x] Route NetworkManager-managed Cisco-compatible profiles through the
    NetworkManager D-Bus adapter. Direct proprietary Cisco profiles remain a
    separate product-scope decision below.
  - [o] (6) Complete the packaged `network-manager-openconnect` migration for
    the Corporate VPN, using `nm-applet` as the host NetworkManager secret agent only
    for OpenConnect profiles that require interactive authentication. Follow the
    separate
    [Task 6 NetworkManager OpenConnect migration](#task-6-networkmanager-openconnect-migration)
    below. Retain the installed Cisco client only as a rollback option until the
    installed native and Flatpak acceptance tests pass.
    Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Complete Task (6) final OpenConnect positive VPN/mount/unmount/ownership…").

- [o] Remove every production invocation classified as obsolete at runtime.
  Test fixtures and standalone transport probes remain outside this boundary.
  Only child (5) remained open; transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) (Task (5) final sandbox acceptance).
  - [x] Remove `nmcli --version` and `systemctl --user --version` dependency
    probes; the typed NetworkManager and user-systemd adapters now test D-Bus
    availability directly.
  - [x] (2) Replace the `journalctl --user _SYSTEMD_INVOCATION_ID=...` mirror
    pending-count scrape with structured rclone or app-owned state. Preserve
    current-invocation isolation, truncation/error handling, and accurate
    queued/in-progress/completed counts, then remove the production
    `Journalctl` executable path. Scheduled bisync now writes an app-owned
    JSON-lines rclone log and atomically publishes its systemd invocation ID;
    the reader accepts only state matching the unit's D-Bus `InvocationID`,
    ignores a partially written final record, rejects malformed/oversized
    state, and no production `Journalctl` executable remains.
  - [x] (4) Remove runtime `systemd-analyze --user verify` from unit installation.
    Generated units now pass a strict in-process structural validator before an
    atomic write, then `Manager.Reload` and `Manager.LoadUnit` verify systemd's
    `LoadState`, `LoadError`, exact managed `FragmentPath`, and
    `NeedDaemonReload`. A failed reload/load check restores the prior file and
    reloads the rollback. Systemd's parser verification remains in build/tests,
    and the production `SystemdAnalyze` executable path is gone.
  - [x] Replace startup-wide `rclone version` and help/capability probes with
    packaging requirements plus typed, operation-time capability failures.
    Retain equivalent minimum-version/capability coverage in build or focused
    diagnostic tests rather than silently weakening compatibility checks.
    Production inventory now performs path/route discovery only. The exact
    minimum and command/flag matrix remains asserted by diagnostics tests, while
    real rclone operations surface typed runner failures.
  - [x] Remove runtime `onedriver --version`, `onedriver --help`, and
    `onedrive --version` probes using the same packaging and operation-time
    validation policy.
    Debian recommendations, the dependency installer, and focused tests retain
    both engine minimums; real setup, test, mount, and sync operations diagnose
    failures at their operation boundary.
  - [x] Remove runtime `fusermount3 --version` and `fuser --version` probes.
    Keep actual `fusermount3 -u/-uz` failures actionable; `fuser` has no other
    production use and should leave the executable inventory entirely.
    `fuser` and `psmisc` are gone from source and packaging. Production retains
    only the clean and user-confirmed lazy `fusermount3` detach operations.
  - [x] (3) Replace `ip route get <target>` with an in-process kernel route
    selection. An IPv4/IPv6 UDP connect validates the target-specific route
    without sending a packet and is bounded to five seconds with cancellation.
  - [x] (3) Replace `getent hosts <name>` with Tokio's asynchronous system
    resolver. Native loopback resolution, timeout, and cancellation have
    focused coverage. Read-only `localhost` and public `example.com` lookups
    also succeeded over IPv4 and IPv6 inside the Freedesktop 25.08 Flatpak
    runtime with the manifest's `--share=network` permission.
  - [x] (3) Replace `nc -z -w 3 <host> <port>` with a bounded Tokio TCP
    connection. Endpoint parsing and redacted ready/not-ready results remain,
    the connection is limited to three seconds, and cancellation is immediate.
  - [o] (5, high risk) Accept removal of `/usr/bin/sh <mirror-script> ...` from
    manual and scheduled rclone bisync in the final rebuilt Flatpak. Follow the
    separate
    [Task 5 bisync coordinator migration](#task-5-bisync-coordinator-migration)
    below for the remaining packaging and lifecycle gates.
    Source removal is done; final rebuilt-Flatpak acceptance transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Complete Task (5) final sandbox…").
    - Source implementation is complete for both manual and scheduled modes:
      the shell path and executable variant are removed. The source inventory
      now records **Removed**. Keep this final-artifact acceptance item open
      until Task (5)'s rebuilt-Flatpak lifecycle confirms equivalent behavior.

- [o] Keep native source and Debian installations functional through the same
  typed NetworkManager and systemd adapters; isolate Flatpak-specific D-Bus
  permissions and connection setup.
  Native/Debian accepted in v0.5.3 (archive); the Flatpak side transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) (Task (5)/(6) acceptance).

- [o] Add focused tests for the new D-Bus adapters and regression tests proving
  native and Flatpak behavior remain equivalent for VPN-dependent mounts,
  generated services, timers, sleep cleanup, and failure recovery.
  Adapter tests exist and pass in the locked suite; the native-versus-Flatpak equivalence proof is transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) (Task (5)/(6) acceptance).

- [o] Rebuild with `just build` and `just build-changed`, install the resulting
  Flatpak, and live-test NetworkManager/VPN handling plus generated mount and
  mirror service lifecycles before opening the repository pull request.
  Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Build source-based candidate/final Flatpak…").

_Subsection: Task (5): Bisync coordinator migration_

- [o] Complete the restricted coordinator gate across both packaging modes.
  Only the rebuilt-Flatpak lifecycle remained; transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion) ("Complete Task (5) final sandbox…").
  - [x] Inventory the wrapper's behavior for `initial-preview`, `preview`,
    `initial-sync`, `sync`, and `scheduled`, including which steps may mutate
    local, remote, recovery, work-state, and initial-sync marker data.
    - The reviewed mode/mutation matrix, common transaction ordering, scheduled
      progress contract, out-of-wrapper responsibilities, and migration gaps are
      recorded in [Bisync Coordinator Inventory](docs/engineering/2026-10-10-bisync-coordinator-inventory.md).
      This inventory changes no execution path and is the equivalence contract
      for the remaining design and implementation stages.
  - [x] Use one Rust coordinator for both manual and scheduled runs so their
    backup, ownership, SharePoint, progress, and retention behavior cannot
    drift. The coordinator exposes only the five fixed operation modes and a
    validated connection identity; mode-specific policy selects preview,
    initial, manual, or scheduled behavior without duplicating the transaction.
  - [o] Finish packaging acceptance for the accepted restricted coordinator
    entry point.
    Native/Debian parts accepted; the Flatpak lifecycle step is already transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion).
    - [x] Use two package-specific launch specifications for one Rust worker:
      native/source and Debian units execute the absolute installed Cloud
      Mounter binary, while Flatpak-generated units execute `/usr/bin/flatpak
      run --command=cosmic-ext-applet-mounter
      io.github.uutzinger.cosmic-ext-applet-mounter ...`.
    - [x] Define the worker boundary as a fixed bisync mode plus connection UUID.
      It loads and validates the saved connection and reconstructs the typed
      plan; it accepts no executable, shell fragment, rclone argument, local or
      remote path, recovery path, or serialized connection from the caller.
    - [x] Enter worker mode before graphical startup and before acquiring the
      applet runtime/settings D-Bus names so it can coexist with the panel
      instance. Manual UI operations call the same coordinator library; the
      scheduled service enters it through this restricted worker mode.
    - [x] Add a non-mutating worker probe and confirm both native-direct and
      Flatpak `flatpak run` forms from disposable user-systemd services. Verify
      bounded completion, no window or applet-bus ownership, no new Flatpak
      permission, and rejection of extra or malformed arguments.
      - `--run-bisync probe <connection-UUID>` dispatches before localization,
        async-runtime, GUI, and applet initialization. It performs no config,
        filesystem, network, rclone, or D-Bus operation. The native disposable
        service completed successfully in 6 ms; the Flatpak form completed in
        172 ms. An extra-argument Flatpak service was rejected with status 2,
        focused parser/launch tests passed, and the installed Flatpak permission
        set remained unchanged.
    - [x] Replace the probe with the production fixed-mode entry point after the
      coordinator exists and remove the shell service from production source.
      - [x] Implement the production entry point. It accepts only one of the
        five fixed modes plus a connection UUID, reloads the authoritative
        saved connection, reconstructs the typed plan, and enters before GUI
        or applet-bus startup. Generated scheduled services now use
        `--run-bisync scheduled <UUID>` for both native and Flatpak package
        launch forms.
      - [x] Remove the shell service implementation from source. The legacy
        renderer and `Executable::Sh` variant are gone; scheduled unit tests
        reject a service payload containing either a shell or raw rclone
        arguments.
      - [x] Repeat the installed native user-manager test with disposable
        mirrors. The October 11 native release build exactly matched the
        installed user-local binary. Regenerated units invoked only the
        restricted Rust worker; manual, initial, scheduled, Pause, and Repair
        lifecycles passed without a shell or surviving storage process.
      - [o] Repeat the production worker lifecycle from the final rebuilt
        Flatpak before checking the packaging-mode parent item.
        Transferred to [Release 0.5.4](#release-054--engine-decision-and-flatpak-completion).
  - [x] Confirm scheduled execution can safely use the accepted Rust
    coordinator. The installed timer invoked the restricted worker, published
    matching systemd invocation state, completed successfully, and left no
    shell or storage process; no scheduled-shell exception is retained.
  - Reject the shortcut of invoking the existing raw typed bisync request: it
    omits required recovery preparation, ownership checks, SharePoint guards,
    post-sync verification, and successful-run-only retention cleanup.
  - [x] Define engine-specific offline Repair contracts before implementation and
    keep them separate from online FUSE repair.
    - The rclone bisync contract stops and disables the timer before stopping
      the service, resets only observed failed state, preserves the bisync
      safety lock and recovery guidance, and never triggers an implicit resync
      or deletes data.
    - The OneDrive Offline Mirror (`abraunegg/onedrive`) contract stops and
      disables its continuous monitor without looking for an rclone timer and
      preserves its client database and engine state. It never applies the
      online onedriver lazy-detach behavior.
    - The accepted shared, rclone bisync, and `abraunegg/onedrive` contracts,
      partial-failure UI matrix, and separate installed-acceptance boundaries
      are recorded in [Offline Mirror Repair Contracts](docs/engineering/offline-mirror-repair-contracts.md)
      and requirements FR-060A through FR-060C.

### From: Release build workflow follow-up — October 13, 2026

- [ ] Verify the new hosted promotion workflow with the next approved immutable
  release. Source/offline tests and live metadata validation are not hosted
  publication acceptance; do not rebuild 0.5.3 merely to test this workflow.


## Open items carried forward from v0.5.6

### From: 0.5.5: legacy abraunegg engine removal

- [ ] Repeat package-specific upgrade acceptance before claiming Debian or Flatpak
  removal-release support. No Debian or Flatpak package was built or installed in
  this phase.
  Include the retained retired-profile missing-service regression in this same
  disposable upgrade check: absent retired unit must not cause recurring refresh
  warnings, while the unsupported row remains visible and its data preserved.

### From: 0.5.5 GUI Clean Up

  - [ ] October 22 Box Offline initial Preview failure: operator reopened the
    saved connection, Preview failed (recalled exit status 7), and retry was
    unavailable. Diagnosis and source repair are complete: the recovery directory
    lacked an exclusion. Only installed whole-root retry remains open; the
    completed subfolder Preview/Sync and recovery-copy checks are recorded below.
    - [x] Expose bounded, redacted engine diagnostics on failed mirror commands:
      focused tests, check, localization and gate pass. October 22 installed
      screenshot confirms diagnostic rendering and backup-directory overlap.
    - [x] Correct the Offline main-applet toggle after a failed Preview: paused
      indication now derives independently from cached unit observations while
      retaining failure/Repair state. Check, four focused tests and gate pass;
      October 22 native Google failure/recovery check passes: toggle stayed off,
      Repair available, then Preview/Sync passed after repair and folder restore.
      Flatpak rendering acceptance remains pending.
    - [x] Fix Box/Google root-mirror recovery exclusion: installed diagnostic
      identifies backup-directory overlap. Established subfolder filters preserved;
      focused/check/gate and disposable real-engine root Preview/recovery pass.
      Installed whole-root Box acceptance remains pending.

- [ ] SharePoint whole-library installed acceptance remains separate: use a
  suitable small library or record an explicit limit. Archive-subfolder success
  does not establish whole-library acceptance.

- [ ] October 22 0.5.5 release preparation started: finalize source review and
  release metadata, freeze approved application/packaging commits and update the
  old Flatpak pin before the single release build. Use the combined package
  checklist in `docs/engineering/cosmic-submission-audit.md`; install/upgrade
  acceptance, tag and publication remain separate. COSMIC repository PR later.
  - [x] October 22 README refresh: align current controls, engine retirement,
    setup/authentication, remote management and scheduling with 0.5.5. Preserve
    operator screenshot/layout edits; distinguish published downloads from candidates.
  - [x] Read-only Flatpak preflight: all four required x86_64 refs available;
    dirty packaging checkout blocks build. Old 0.5.4 app pin identified separately.
    Cargo vendor parity tests pass; 23 declared grants and retained host-engine
    rationale reviewed. No build, install or dispatch performed.
  - [x] Approved source freeze: b43f316 records 0.5.5 implementation/tests/docs;
    Flatpak app pin updated to its full SHA in a separate packaging commit.
    Push Buttons remains untracked. Final release metadata/package acceptance
    are pending; no push, tag, build or publication implied.
  - [x] October 22 release metadata finalized for package preparation: stable
    AppStream 0.5.5, Debian unstable entry/date and versioned release notes/index.
    Native/package evidence and whole-root limits remain explicit. Operator
    removed Push Buttons after its inventory moved to engineering documentation.
    Finalized app inputs committed as 13e204e; Flatpak pin refreshed to its full
    SHA before building. Package acceptance, builds and publication remain separate.
  - [x] October 22 pushed cd1b465 after upstream fetch/reconciliation (0 behind,
    4 ahead), verified remote identity and dispatched Debian run 39842941118
    (six targets) and Flatpak run 39842934431 (both architectures). Both runs
    were in progress at confirmation; artifacts/acceptance are not yet passed.
  - [x] October 22 Flatpak run 39842934431: both architectures built
    successfully. Maintained candidate inspector downloaded and verified source/
    provenance/checksums/metadata for both bundles; receipt release-promotion-4fdzna92.
    Installed package acceptance remains pending. Debian last observed 3/6 passed
    (all arm64), amd64 still running; existing tracker continues, no redispatch.
  - [x] October 22 Ubuntu 26.04 amd64 retry: operator approved canceling
    the slow dependency-download job after about 38 minutes. Same run 39842941118
    attempt 2 retries only that target at cd1b465 (job 120068845122). Five other
    targets retained success. Retry and six-package download/verification passed;
    receipt target/artifacts/ci-39842941118/receipt.json. Installed acceptance pending.
  - [x] October 22 test-computer Debian smoke: operator confirms installed
    package version 0.5.5 and panel applet loads/looks as expected after guided
    Ubuntu 24.04 amd64 package installation. Native UI smoke only; independent
    running-process identity, Settings, connection lifecycle and retained-profile
    upgrade checks remain separate. Duplicate Flatpak removal not confirmed.
  - [x] October 22 test-computer Debian Settings/editor smoke: following
    gear/editor guidance, operator reports all looks as expected. Accept reported
    Settings/editor appearance and absence of communication warning; backend
    connection lifecycle and retained-profile upgrade acceptance remain separate.
  - [x] October 22 test-computer Debian Online smoke: operator reports
    Test and Mount succeeded, then Unmount returned the toggle to off. Provider
    and file-list/content observations were not separately specified; accept this
    reported package lifecycle only. Mirror/legacy upgrade/Flatpak remain separate.
  - [x] October 22 test-computer Debian Offline smoke: operator reports
    the guided small-subfolder Preview/Sync Now/download test passed. Accept
    reported manual mirror package smoke; scheduled worker, retained-profile
    upgrade and Flatpak acceptance remain separate.
  - [x] October 22 test-computer Flatpak runtime/UI smoke: screenshot of
    flatpak ps identifies Cloud Mounter running in the sandbox; operator confirms
    popup/Settings/editor look okay after guided checks. Exact installed OSTree
    commit and connection/portal/worker/upgrade checks remain separate.
  - [x] October 22 test-computer Flatpak Online smoke: operator reports
    the guided Test/Mount/folder listing/Unmount check passed, with toggle off.
    This accepts the scoped installed sandbox Online lifecycle; mirror, exact
    installed commit and retained-profile/upgrade checks remain separate.
  - [x] October 22 test-computer Flatpak business OneDrive Offline: operator
    reports Sync Now completed, then a cloud-deleted file also disappeared
    locally. Accept reported sync completion and cloud-to-local deletion;
    recovery-copy presence, initial download and scheduling remain separate.
  - [x] October 22 test-computer Flatpak business OneDrive recovery: operator
    confirms the cloud-deleted file is preserved in the configured local recovery
    folder. Presence accepted; restore/content integrity and scheduled execution
    were not separately tested.
  - [x] October 22 test-computer Flatpak exact identity: operator confirms
    installed OSTree commit b8f91a7bb2c6a0b321ee887718f488131bbe42798cd3944e1f5d07473b929098,
    matching the inspected x86_64 candidate from run 39842934431. Scoped sandbox
    UI/Online/manual business-mirror deletion/recovery results apply to this artifact.
  - [o] October 22 operator skips the 15-minute final Flatpak scheduled-worker
    check. Record exact-candidate scheduled execution as untested; reuse earlier
    timer evidence only at its original scope. Manual Flatpak sync/recovery passed.
  - [x] October 22 tag preparation: approved isolated release/0.5.5 branch
    and v0.5.5 tag point to built packaging cd1b465. Maintained release script
    reused verified Debian run 39842941118; no rebuild/publication. Receipt:
    target/task-runs/release-prepare-v055/summary.json. README/evidence remain
    later master commits; package upgrade limitations remain explicit.

### From: 0.5.5 installed/package acceptance before COSMIC submission — October 23, 2026

- [ ] Test active-transfer sleep faults, or retain explicit coverage limits.
  October 24: idle VM suspend/wake feasibility failed before transfer testing
  (graphics blockage, then no observed timed/key wake); VM recovered. Active-
  transfer sleep remains blocked, with no applet cause established. Preserve
  detailed failure/recovery chronology in completion notes.
  New feasible experiment: host 8.4.5 emits ICH9-LPC.disable_s3=1 for q35+pve1.
  Back up configuration and cleanly shut down before enabling S3 explicitly;
  cold-boot and check for guest deep sleep before another idle test.
  Operator reports stopped, follows S3-enable/start guidance; guest now shows
  s2idle [deep]. Idle S3 suspend/wake verification is next; no pass yet.
  Subsequent guest-agent suspend request could not be delivered; QEMU reports
  running and SPICE output inactive. Recover and inspect previous-boot sleep
  logs before another suspend or display/firmware change; S3 entry unconfirmed.
  Previous-boot systemd log now shows suspend returned and service finished
  successfully (14:13:31–14:14:23). Kernel sleep mode and graphics/session
  recovery still need diagnosis; no active-transfer sleep acceptance yet.
  Kernel now confirms suspend entry (deep), waking from S3, low-level resume
  complete and suspend exit. Desktop/SPICE recovery remains unsuccessful; inspect
  unfiltered resume warning/trace before another configuration change.
  Unfiltered log shows an unchecked MSR write during CPU-state restoration,
  followed by CPUs/devices returning and suspend exit. The warning does not
  establish the cause of the inactive display; host CPU/QEMU compatibility
  remains to be checked before another idle experiment.
  Host confirmed Ryzen 9 5900XT and pve-qemu-kvm 9.2.0-7. Temporary
  x86-64-v2-AES CPU experiment caused desktop application launching to fail;
  logout/reboot controls remained available. Operator reports restoring
  cpu: host. Subsequent diagnostics found guest networking disabled and no
  routes; enabling networking restored reported operation. Cause of the
  disabled networking and its relationship to application launching remain
  unconfirmed. Active-transfer sleep acceptance remains outstanding.

### From: 0.5.5 Flatpak Pull Request, AI consideration

- [ ] Prepare the actual COSMIC repository submission after the planned 0.5.5
  changes; operator authors and acknowledges the contribution. Obtain maintainer
  decisions on host execution/dependencies and runtime/portal compatibility.

### From: 0.5.5 validation and expansion backlog

- [ ] Extend installed Flatpak coverage beyond the accepted 0.5.5 UI/Online and
  manual business OneDrive mirror/deletion/recovery smoke: provider-specific
  setup/browser consent, portal-grant persistence, generated host service/timer
  behavior, and clean-profile mount/mirror/VPN/uninstall combinations. The final
  October 22 scheduled-worker check was skipped; October 24 personal OneDrive
  scheduled download/upload passed on the final x86_64 Flatpak (see pre-submission
  acceptance above). Reuse tests at their recorded scope; local prototypes are
  separate evidence.

- [ ] After COSMIC repository acceptance, check Store discovery, installation,
  updates and removal from that channel. GitHub bundle availability and its
  installed smoke checks do not establish COSMIC Store acceptance.

- [ ] If later needed, broaden installed SFTP error-notice checks to host-key,
  unreadable-file, permission, agent, and timeout variants, and live-check a
  VPN-bound SFTP connection. Direct protocol and automated classifier tests
  already cover these errors; they are not repeat gates for the native release.

- [ ] Broaden Google Drive `--fast-list` testing to a larger ordinary drive and
  shared drive, including API/rate-limit behavior; repeat cloud cold-cache
  preload trials without reading or changing file contents. Root-first browsing
  improvement already passed natively; selectable shallow-depth scopes remain
  deliberately out of scope.

- [ ] Live-check Box and SMB preload on suitable cloud/LAN shares, and shared
  cancellation on OneDrive (onedriver), Box, SMB, and Google Drive's RC refresh
  when suitable active-preload shares are available.

- [ ] Extend native/Flatpak Settings/editor visual coverage to alternate scaling,
  long lists, long or localized titles/labels, all-window keyboard/focus behavior,
  editor-save edge cases and background status updates. Native Return/Tab/focus,
  light/dark appearance at usual scaling, shared Save confirmations and scoped
  packaged Settings/editor smoke already passed. OneDrive rclone Offline setup
  exists; new/existing-remote verification has native acceptance.

- [ ] Exercise the full Cisco/NetworkManager password/MFA, concurrent-request,
  and rejected-credential path with a real VPN profile; add the separately
  planned waiting/Cancel/Retry UI before accepting that extended workflow.
  Include a VPN-bound SFTP connection when that combination is available.

- [ ] Broaden the shipped rclone OneDrive Offline mirror's testing: very large
  trees, shared-with-me and SharePoint-backed libraries, personal vault, Graph
  throttling (HTTP 429) and retry behavior, Office-document metadata changes,
  and tenant conditional-access/consent policies. These scenarios do not imply
  additional supported target types; review support boundaries before testing.

- [ ] Evaluate whether a debounced local-change trigger (starting one scheduled
  bisync after local edits) is worth a separate watcher, since scheduled polling
  replaces abraunegg's immediate local upload. Measure CPU/power first; do not add
  a second writer to a mirror.

- [ ] Exercise repeated logind/inhibitor and native/Flatpak lid/menu suspend
  fault cases, then investigate the separately reported onedriver (OneDrive
  Online) sleep hang with journal evidence. Reuse normal/idle sleep observations
  only at their recorded scope; see the [historical acceptance map](docs/engineering/release-054-acceptance-audit.md)
  and [archived execution notes](docs/archive/task-list-completion-notes-through-v0.5.4.md).
  Those observations do not establish active-transfer or repeated fault handling.
