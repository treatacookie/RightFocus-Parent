# Changelog

All notable changes to RightFocus will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.11.1] - 2026-12-12
### Changed
- **Per-Child Android Linking Entry Point ([FEATURE-015](FEATURES_AND_BUGS.md#feature-015)):**
  - Moved **Link Android** into each child profile's action row; opening it preselects that profile while retaining optional multi-profile selection.

## [0.11.0] - 2026-12-12
### Added
- **One-Scan Android Parent Linking & Independent Multi-Parent Relay Sync ([FEATURE-014](FEATURES_AND_BUGS.md#feature-014)):**
  - Added **Link Android Phone** to Windows **Manage Children**, generating a time-limited `RFA1-...` QR handoff with selected child profiles, decryption keys, optional category rules, and optional history.
  - Added locally encrypted history snapshots with temporary 24-hour Cloudflare Relay storage; Android imports and decrypts the snapshot locally, then removes the relay copy.
  - Added per-Parent relay consumer cursors and safe batch cleanup so Windows and Android can sync independently without consuming each other's queued data, plus linked-device management.

## [0.10.0] - 2026-12-07
### Added
- **Resilient 3-Layer Child Agent Supervision & Native Watchdog ([FEATURE-013](FEATURES_AND_BUGS.md#feature-013)):**
  - Added ultra-lightweight native Win32 Rust watchdog crate (`child-watchdog/` → `RightFocus-Watchdog.exe`, ~358 KB, ~1.5 MB RAM, 0.00% idle CPU via `WaitForSingleObject`, zero external DLLs) bundled inside the single `RightFocus-Child-Setup-<ver>.exe` installer.
  - Added pure native Windows Task Scheduler 2.0 COM client (`shared-core/src/supervision.rs`, zero PowerShell/subprocess spawning) registering strictly one-way (AV-clean) redundant supervision tasks: `RightFocusChildWatchdog_<user>` (1 min + Logon, `IgnoreNew`, battery-safe, `PT0S`) and independent fallback `RightFocusChildFallback_<user>` (2 min + Logon, `<1 ms` `--watchdog` mutex short-circuit), plus optional elevated `--admin-lock` SDDL protection for Standard User child accounts.
  - Added clean-exit coordination (`.updating` TTL lock, `.shutdown-signal`, hidden `WM_QUERYENDSESSION`/`WM_ENDSESSION` listener, and `GetTickCount64` boot-session check) so silent auto-updates, uninstalls, reboots, and power cuts never cause race conditions or false alerts.
- **End-to-End Encrypted Tamper Alerts & Parent Protection UI ([FEATURE-013](FEATURES_AND_BUGS.md#feature-013)):**
  - Extended `RFSyncBatchPayload` with backwards-compatible AES-256-GCM encrypted `tamperEvents` (zero Cloudflare Relay Worker redeployment required), backed by a lock-free NDJSON watchdog spool and immediate push wakeup in `child-agent/src/sync_pusher.rs`.
  - Added SQLite `tamper_events` table and `get_tamper_events` / `acknowledge_tamper_events` / `clear_tamper_events` Tauri IPC commands on the Parent PC.
  - Added Child-scoped alert pills in the Profile Dropdown (`! N`), an expandable **Child Agent Protection Alert** banner with **Mark Reviewed** on the Child Dashboard, and a collapsible **Agent Protection & Restart Log** inside each Child Profile card on **Manage Children**.

### Changed & Fixed
- **Release Panic Unwind Recovery & Icon-Free Child Binaries ([FEATURE-013](FEATURES_AND_BUGS.md#feature-013)):**
  - Switched `[profile.release]` in `Cargo.toml` from `panic = "abort"` to `panic = "unwind"` so all internal `std::panic::catch_unwind` watcher/sync/updater recovery loops work in release builds.
  - Removed embedded icon resources from `RightFocus-Child.exe` and `RightFocus-Watchdog.exe` (`child-agent/build.rs`, `child-watchdog/build.rs`) while retaining full PE version metadata (`TreatACookie`), and added `RightFocus-Watchdog.exe` to CI zero-external-CRT `dumpbin` verification.

## [0.9.6] - 2026-11-29
### Added
- **Persisted Updated Date & Time Transparency ([FEATURE-012](FEATURES_AND_BUGS.md#feature-012)):**
  - Added `updater::init_updated_timestamp()` persisting `app_updated_version` and `app_updated_at` (epoch ms) in local SQLite `settings` on version upgrades and `--updated`/silent-update launches while preserving the original timestamp across normal PC reboots and all transient status TTL resets.
  - Added `fmtUpdatedAt()` (`29 Nov 2026, 3:16 PM`) and displayed `Updated: <date & time>` permanently beneath `Current Version` in **Settings → Software Updates** (`SoftwareUpdatesCard.tsx`) and `· Updated <date & time>` beside `Version` in **Support → About** (`Support.tsx`), backed by unit test `test_updater_updated_at_resolution_and_ttl_preservation`.

## [0.9.5] - 2026-11-27
### Fixed
- **Windows Search, Desktop & Startup Shortcut Naming + Automatic Upgrade Migration ([BUG-028](FEATURES_AND_BUGS.md#bug-028)):**
  - Updated `src-tauri/installer.nsi` to install Start Menu (`$SMPROGRAMS\RightFocus Parent\RightFocus Parent.lnk`), Desktop (`$DESKTOP\RightFocus Parent.lnk`), and Startup (`$SMSTARTUP\RightFocus-Parent.lnk`) shortcuts under the full **RightFocus Parent** name so Windows Search, Desktop, and Task Manager Startup Apps distinguish it cleanly from **RightFocus Solo**.
  - Added seamless upgrade migration in `installer.nsi` and `src-tauri/src/store.rs` to replace legacy generic `RightFocus.lnk` shortcuts on update without duplicating shortcuts or recreating user-deleted Desktop/Startup shortcuts during `--updated`.
  - Fixed `store::is_autostart_registered()` to check `$SMSTARTUP\RightFocus-Parent.lnk`, added `publisher` and `copyright` PE metadata to `src-tauri/tauri.conf.json`, and aligned edition copy in `Settings.tsx`, `main.rs`, and `cloudflare_deployer.rs`.

## [0.9.4] - 2026-11-27
### Fixed & Improved
- **Dashboard `Top Window Titles` Width Protection, Prioritized Split & Full-Title Hover Tooltip ([BUG-026](FEATURES_AND_BUGS.md#bug-026)):**
  - Replaced the bottom `50/50` grid split with `.grid.dashboard-top-split` (`minmax(250px, 0.85fr) minmax(0, 1.65fr)` — ~34% **Top Apps** with a 250 px floor, ~66% **Top Window Titles**, stacking cleanly below `920px`) and hardened `.grid.cols-2`, `.grid.cols-3`, `.settings-columns`, `.main`, `.card`, and `.stacked-bar-*` with `minmax(0, ...)` / `min-width: 0` plus `.card-header-nowrap` so long window titles never blow out card widths or clip `View all →` / durations.
  - Upgraded `BarList` (`variant="stacked"`) with strict single-line ellipsis truncation (`.stacked-bar-text`) and an instant, viewport-clamped dark floating hover tooltip (`.barlist-tooltip`) showing app swatch, app name, exact duration, and the full multi-line wrapped window title on both **Dashboard** and **Top Window Titles**.
- **Dashboard `Today — Hourly Timeline` Footer Accuracy Fixes & Visual Redesign ([BUG-027](FEATURES_AND_BUGS.md#bug-027)):**
  - Fixed the `slot.start * 1000` epoch-millisecond double-multiplication bug in `Dashboard.tsx` that caused backwards/incorrect **Peak Focus** and **Active Span** hours; upgraded **Peak Hour** to display clear hour window + active duration + dominant app (`15:00 – 16:00` / `56m · Code`) and **Active Span** to minute-accurate `firstSeen – lastSeen` with active hour density and `24:00` midnight clamping.
  - Excluded `AFK` from `Today's Apps`, added `% active` context to **Idle / AFK**, replaced Windows emojis with crisp monochrome/accented inline SVG icons, and redesigned `Today's Apps` into a full-width breakdown with a 6 px segmented color proportion bar, interactive hover cross-highlighting, percentage shares, and `+N other` roll-up.
  - Reconciled `mockBridge.ts` daytime AFK calculation, today range totals, varied afternoon peak curve, and extra-long Unicode/GitHub window titles for interactive mock harness testing; codified the mandatory `--mock-harness` display rule in `AGENTS.md`.

## [0.9.3] - 2026-11-27
### Fixed & Hardened
- **Auto-Updater Reliability & Security Hardening for Parent & Child Agent ([FEATURE-011](FEATURES_AND_BUGS.md#feature-011)):**
  - **Sleep-Resilient Scheduler & Retry Backoff:** Replaced fixed 6h/2h `thread::sleep` loops with a 60-second wall-clock scheduler and exponential retry backoff (`2m → 10m → 30m → 60m`) so boot Wi-Fi latency and laptop sleep/hibernation never cause missed updates.
  - **Automatic Direct (`NO_PROXY`) Fallback & Strict Redirects:** Enforced `WINHTTP_OPTION_REDIRECT_POLICY_DISALLOW_HTTPS_TO_HTTP` (blocking HTTPS → HTTP downgrade) and added automatic `WINHTTP_ACCESS_TYPE_NO_PROXY` retry if `AUTOMATIC_PROXY` encounters broken WPAD/PAC configurations.
  - **Minimized-Window Auto-Install & Staged Download Preservation:** Treated minimized windows (`is_minimized() == true`) as eligible for idle-gated silent install, preserved verified staged installers across subsequent checks unless a newer version is published, wrote installers atomically via `.exe.part` → `fs::rename`, and immediately canceled staged auto-installs when `auto_update` is toggled off in Settings.
  - **Visible Manual Restart & Shortcut Preservation:** Manual **Install & Restart** now reopens the app window visibly (`--updated`), silent background updates relaunch hidden in tray (`--updated --silent-tray`), and `src-tauri/installer.nsi` preserves existing Desktop/Startup shortcut choices during `--updated` upgrades with `.onInit` `InstallLocation` fallback.
  - **Rotating Local Diagnostics & Child Agent Parity:** Added bounded rotating `%APPDATA%\rightfocus-parent\updater.log` (128 KB + `.log.old`) and upgraded `RightFocus-Child` (`child-agent/src/updater.rs`) to native WinHTTP + mandatory CNG SHA-512 verification + filename sanitization + resilient `is_installed_dir()` protection while keeping 100% of `BUG-004`/`BUG-010` zero-data-loss exit safeguards and antivirus protections intact.

## [0.9.2] - 2026-11-27
### Added
- **Stepped-Up Native Win32 Auto-Updater & `Software Updates` Card ([FEATURE-010](FEATURES_AND_BUGS.md#feature-010)):**
  - Upgraded `src-tauri/src/updater.rs` to QuickShot's native Win32 `winhttp.dll` + Windows CNG `bcrypt.dll` SHA-512 architecture with mandatory SHA-512 enforcement, safe installer filename sanitization, live download progress, `is_installed_mode()` protection against overwriting dev builds, and rollover-safe Win32 `GetLastInputInfo` 3-condition smart idle gating.
  - Added 6-second auto-expiring transient status TTL (`TRANSIENT_STATUS_TTL_SECS = 6`) so `"Up to date"` and `"Check failed"` results automatically clear back to `"Idle"` instead of lingering indefinitely, while `"Update ready"` stays persistent until installed.
  - Introduced the dedicated **Software Updates** card (`src/components/SoftwareUpdatesCard.tsx`) in Settings featuring transient top-right pills (hidden when idle), `Auto-download & install updates` toggle, `Check for Updates` / `Install & Restart` action button, 2-line version stack (`SHA-512 verified` / `Latest Version: vX.Y.Z` + `Installs when idle` directly above permanently visible `Current Version: vX.Y.Z`), and interactive Test Harness state preview buttons.
  - Clicking **Check for Updates…** in the system tray now opens the window directly to the **Settings** tab, and unit tests verify the smart idle gate, 6-second TTL expiry, version labels, manifest parsing, and CNG SHA-512 digests (4/4 passing).
- **Resilient 3-Tier NSIS Acquisition in Cloud CI/CD:**
  - Hardened `.github/workflows/release.yml` with a 3-tier fail-fast NSIS installation chain (official SourceForge NSIS 3.11 portable archive → `winget` → `choco`) exporting `MAKENSIS_PATH` so cloud builds are immune to Chocolatey outages.

## [0.9.1] - 2026-11-24
### Added
- **"Manage Children" Profile & Cloud Management Refinement:**
  - Modernized the Child Devices page into a dedicated `Manage Children` control hub with styled profile count badge (`X Profiles`).
  - Integrated active state tracking into the sidebar profile dropdown (`👨‍👧‍👦 Manage Children` with two-tone orange glow `.theme-manage-children`) so users always know their navigation context.
  - Enhanced top context banners with `Manage Children & Cloud Sync` summary and quick `← Back to Dashboard` return action.
  - Selecting any profile from the dropdown menu while managing children automatically switches device and returns to the Dashboard.

### Fixed
- **Test Harness Concurrency & WebView2 Isolation:**
  - Directed the mock test harness (`--mock-harness`) to an isolated temporary user data directory (`%TEMP%\rightfocus-parent-mock-webview`), completely resolving `0x800700AA (The requested resource is in use)` and allowing the mock test window to run side-by-side with the installed background tracker.
  - Bypassed live SQLite database initialization (`db::init_db()`) and single-instance named pipes during mock mode, preventing file locks and process collisions.
  - Added clean exit handling (`app.exit(0)`) on mock window close.
  - Refined `npm run test:app` to automatically clean up previous debug test instances without ever touching the live tracker in `AppData`.

## [0.9.0] - 2026-11-24
### Added
- **Top Window Titles Analytics ([FEATURE-008](FEATURES_AND_BUGS.md#feature-008)):**
  - Added dedicated `Top Window Titles` tab and full-page analytics view (`TopTitles.tsx`) across both Parent and Solo editions.
  - Implemented backend database query `store::get_top_titles` in Rust with AFK interval exclusion, timeframe aggregation, and IPC bridge exposure.
  - Added unit test `test_top_titles_empty_range` verifying empty range safety.
- **Stacked 2-Tier Bar Layout & Vibrant Progress Tracks:**
  - Modernized `BarList` component with 2-tier stacked card layout (`variant="stacked"` as default standard), displaying title/badges on tier 1 and full-width progress tracks on tier 2.
  - Applied stacked bars across Top Apps, Top Window Titles, Categories Breakdown, and Dashboard 7-Day card.
- **Today's Timeline Live Summary & Interactive App Legend:**
  - Enhanced the `Today — Hourly Timeline` card on the Dashboard with a 3-column key highlights bar:
    - ⚡ **Peak Focus:** Identifies the single most productive hour of the day and its active duration.
    - ⏱ **Active Span:** Displays the work span from the first active hour to the last.
    - ☕ **Idle / AFK:** Displays total recorded idle/break time today.
  - Added interactive `Today's Apps` colored chip legend matching the timeline bar segment colors, explaining what each color represents at a glance.
- **Streamlined Navigation & Context-Aware Device Management:**
  - Simplified sidebar navigation into a single, clean list with zero artificial section headers or dividers, matching between Parent and Solo.
  - Removed `Child Devices` from the main activity tab list; child device pairing, statuses, and relay tokens are now accessed cleanly via the top Profile pull-down (`+ Add / Manage Children…`) and context banners.

### Fixed
- **Cloud CI/CD Frontend Build Order:**
  - Fixed GitHub Actions release workflow failing on `cargo test --workspace` by adding `npm run build` immediately before cargo test, ensuring `frontendDist` (`../dist`) exists at compile time.
- **Mock Test Harness Single-Instance Resilience:**
  - Enabled `tauri_plugin_single_instance` unconditionally across all launch modes, eliminating `0x800700AA (The requested resource is in use)` panics when running multiple mock test instances.
- **Mock Window Native Controls Passthrough:**
  - Connected mock bridge handlers for `windowMinimize`, `windowMaximize`, and `windowClose` directly to native Win32 window APIs so frameless titlebar controls function smoothly during mock testing.

## [0.8.7] - 2026-11-24
### Added
- **Cloud CI/CD Pipeline ([FEATURE-007](FEATURES_AND_BUGS.md#feature-007)):**
  - Added GitHub Actions workflow (`.github/workflows/release.yml`) matching QuickShot Trigger Mode 1.
  - Automatically runs builds, TypeScript checks, Rust tests, and zero-CRT import validation on pushes to `main` with code changes (ignoring `.md` and `.gitignore`), saving 14-day private preview artifact bundles.
  - Enables on-demand publishing to `treatacookie/RightFocus-Parent` via `workflow_dispatch` with manual `publish_to_treatacookie: true` confirmation and `TREATACOOKIE_RELEASE_TOKEN` repository secret.

### Fixed
- **Smart Idle-Gated Auto-Install for Background Updates ([BUG-025](FEATURES_AND_BUGS.md#bug-025)):**
  - Implemented smart idle-gating in `src-tauri/src/updater.rs` matching QuickShot v0.4.5 to eliminate disruptive mid-session app restarts.
  - Decoupled installer downloading from app termination: when a background update finishes downloading, it transitions to `"downloaded"` and sets `pending_auto_install = true`.
  - Automatic restart occurs only when all three conditions hold simultaneously:
    1. Main window is hidden or minimized to system tray.
    2. At least 2 minutes have elapsed since the user last interacted with RightFocus.
    3. At least 60 seconds of OS-wide user keyboard/mouse idle time via Win32 `GetLastInputInfo`.
  - Added user interaction tracking on window focus, move, resize, close, and tray menu clicks.
  - Added unit test `test_updater_smart_idle_gate` covering the three-condition gate.

## [0.8.6] - 2026-11-22
### Added
- **Native Desktop App Test Harness via `cargo run -- --mock-harness` ([FEATURE-006](FEATURES_AND_BUGS.md#feature-006)):**
  - Added full support for running `cargo run -- --mock-harness` out-of-the-box (matching `QuickShot`).
  - Dynamically switches the runtime bundle identifier to `com.rightfocus.parent.mock` when `--mock-harness` is detected, creating an isolated WebView2 user data directory (`%LOCALAPPDATA%\com.rightfocus.parent.mock\EBWebView`) that prevents `0x800700AA: The requested resource is in use` panics and allows running side-by-side with running production processes.
  - Bypasses `tauri_plugin_single_instance` check for `--mock-harness` and configures window close (`X`) to terminate cleanly.
  - Updated `tauri.conf.json` so debug builds embed `../dist` directly and run without needing a background Vite dev server.
- **Interactive Zero-Compilation Browser Test Harness ([FEATURE-005](FEATURES_AND_BUGS.md#feature-005)):**
  - Added `npm run test:harness` (`scripts/test-harness.mjs --app`) and `npm run test:harness:browser` (`vite --open`) with high-fidelity mock implementation (`src/mockBridge.ts`).

### Fixed
- **AFK Tooltip Completeness & Parity with Active Segments ([BUG-024](FEATURES_AND_BUGS.md#bug-024)):**
  - Populated exact timestamps for all AFK segments in `src-tauri/src/store.rs` (`first_seen: Some(cursor)`, `last_seen: Some(...)`).
  - Updated `TimelineTooltip` in `src/charts.tsx` to render start-to-end time spans (`Span: HH:MM – HH:MM`), formatted duration (`fmtDuration(seg.secs)`), swatch, and subtitle for AFK intervals with full parity to active segments.
- **Tooltip Freezing on Mouse Exit in Dashboard & Timeline Charts ([BUG-023](FEATURES_AND_BUGS.md#bug-023)):**
  - Added container-level `onMouseLeave` on `.timeline-wrap` in `Timeline24`.
  - Added active `document.addEventListener('mousemove', ...)` in `TimelineTooltip` checking container bounding box coordinates, plus window `blur`, `scroll`, and document `mouseleave` dismissal handlers.
- **Support Page Brand Casing ([BUG-022](FEATURES_AND_BUGS.md#bug-022)):**
  - Updated creator platform button label in `src/pages/Support.tsx` from `"🍪 Treat a Cookie"` to **`"🍪 Treat A Cookie"`** to match `QuickShot v0.3.1`.

### Changed
- **Renamed Bug Tracker to `FEATURES_AND_BUGS.md` ([DOC-003](FEATURES_AND_BUGS.md#doc-003)):**
  - Renamed `BUGS.md` to `FEATURES_AND_BUGS.md` in both repositories and formalized the mandatory interactive Hard Stop approval gate in `AGENTS.md`.

---

## [0.8.5] - 2026-11-20
### Fixed
- **Child Agent `/api/v1/push` Response Deserialization:**
  - Removed `#[serde(alias = ...)]` attributes from `RelayPushResponse` in `shared-core/src/models.rs` so `serde_json` does not reject Relay responses containing both camelCase (`displayName`, `syncIntervalMin`, `latestChildVersion`) and snake_case (`display_name`, `sync_interval_min`, `latest_child_version`) keys in the same JSON object with `duplicate field`.
  - Updated `maybeRestartChildAgent` in `scripts/build-all.mjs` to copy the newly compiled `target/release/RightFocus-Child.exe` over `%LOCALAPPDATA%\Programs\rightfocus-child\RightFocus-Child.exe` before relaunching `--silent`.

---

## [0.8.4] - 2026-11-20
### Added
- **Automatic Child Display Name Synchronization to Child PC (`pairing.json`):**
  - Extended the Cloudflare Relay Worker (`relay-worker/src/index.ts`, `relay-worker/schema.sql`) with automatic online migration (`display_name TEXT` on `devices`) so renaming a child profile or customizing its name during Pairing Code restoration persists `display_name` on the Relay and returns it in `POST /api/v1/push` responses.
  - Updated `RightFocus-Child.exe` (`child-agent/src/sync_pusher.rs`, `child-agent/src/setup_ui.rs`, `shared-core/src/models.rs`) to automatically update `deviceName` inside `%APPDATA%\rightfocus-child\pairing.json` on the Child computer's next check-in, matching how `intervalMin` is synchronized.

---

## [0.8.3] - 2026-11-19
### Added
- **Restore Child Profile via Pairing Code (`RFP-...`) & Local Pairing Code Vault:**
  - Added **Restore via Pairing Code** on the **Child Devices** tab (`src/pages/ChildDevices.tsx`) to reconnect already-paired child computers after resetting, formatting, or replacing the Parent PC without touching the child computer.
  - Added a persistent local Pairing Code Vault (`%APPDATA%\rightfocus-parent\pairing-vault.json`) that automatically records every child pairing code created, updated, or restored along with child details (`Child Display Name`, `Hostname`, `Device ID`, `Transmit Interval`, `Last Seen`), allowing 1-click selection from the **Saved Pairing Codes in Local Vault** list without manual copy-pasting.
  - Added live client-side `RFP-...` Pairing Code validation preview and an editable **Child Display Name** field on restore.
  - Embedded child `"device"` metadata (including `"pairingKey": "RFP-..."`) into child profile JSON backups exported from the **Data** tab (`export_device_json` in `src-tauri/src/store.rs`).

### Fixed
- **Cloudflare Relay Queue Preservation Before Child Profile Restore:**
  - Updated `pull_and_ingest_batches` in `src-tauri/src/sync_client.rs` so queued encrypted batches on Cloudflare D1 for child `device_id`s not yet restored on a reset Parent PC are preserved rather than auto-acknowledged/deleted.
  - Updated `execute_deploy_pipeline` in `src-tauri/src/cloudflare_deployer.rs` to automatically register any locally restored child profiles on the relay and pull queued batches immediately upon connecting Cloudflare.

---

## [0.8.2] - 2026-11-17
### Fixed
- **Static `WebView2Loader` & MSVC Toolchain Migration:**
  - Switched the Windows release toolchain from MinGW/GNU (`x86_64-pc-windows-gnu`) to MSVC (`stable-x86_64-pc-windows-msvc`), statically linking `WebView2LoaderStatic.lib` directly into `RightFocus-Parent.exe` (6.72 MB single executable) and eliminating the external `WebView2Loader.dll` file so antivirus or reboot cleanup can never separate the loader DLL from the binary.
  - Added `static_vcruntime = "3.0"` to `child-agent/build.rs` (matching `src-tauri`) so neither `RightFocus-Parent.exe` nor `RightFocus-Child.exe` depends on `VCRUNTIME140.dll`.
  - Updated `src-tauri/installer.nsi` and `scripts/build-all.mjs` to remove the external `WebView2Loader.dll` requirement and clean up any leftover `WebView2Loader.dll` during upgrade.
  - Updated `src-tauri/src/main.rs` so `.silent-update-tray` is always consumed on first startup even when `--updated` is passed on the command line.
- **Developer Build Background Child Agent Continuity:**
  - Updated `scripts/build-all.mjs` to check if `RightFocus-Child.exe` is active prior to `taskkill` and automatically relaunch `%LOCALAPPDATA%\Programs\rightfocus-child\RightFocus-Child.exe --silent` in detached mode after compilation completes.

---

## [0.8.1] - 2026-11-15
### Changed
- **Support Copy Refinement & Plain-Language Terminology:**
  - Updated Support hero and About sections to accurately describe Parent edition: local analytics on Parent PC + end-to-end encrypted sync for child computers with zero central servers.
  - Replaced confusing "zero-knowledge" cryptography jargon with "100% Private & End-to-End Encrypted".
  - Version bump to 0.8.1 aligned with RightFocus Solo v0.8.1.

---

## [0.8.0] - 2026-11-15
### Changed
- **Cross-Edition Referral & Privacy Copy Clarification:**
  - Added transparent attribution and referral links to **RightFocus Solo** (`treatacookie/RightFocus-Solo`) across the Support tab and Overview documentation.
  - Clarified zero-knowledge privacy copy: replaced "zero creator servers" with "100% private with no central servers or external databases".

---

## [0.7.9] - 2026-11-15
### Changed
- **Harmonized Edition Branding & Release Metadata:**
  - Updated the Support tab `About RightFocus` card to `About RightFocus Parent` with explicit edition naming.
  - Aligned release name to `RightFocus Parent v0.7.9` across release automation scripts and GitHub Releases.
  - Updated NSIS installer running-process warning dialog to explicitly identify `RightFocus Parent`.

---

## [0.7.8] - 2026-11-08
### Fixed
- **Timeline Hour Breakdown AFK Gap Retention:**
  - Resolved an issue in `get_timeline` (`src-tauri/src/store.rs`) where a long-running foreground window event spanning intermittent idle breaks lost all internal AFK intervals from the column stack.
  - Slices window events into separate continuous active segments and explicitly emits intermediate `AFK` segments so the hour column accurately stacks to the full 60 minutes and later segments (such as Chrome at 13:50–14:00) align to their exact wall-clock time rather than drifting downward.
  - Capped `smooth_afk` at `60s` so genuine multi-minute idle periods are preserved and never swallowed.

---

## [0.7.7] - 2026-11-07
### Added
- **Smart `✨ Suggested Uncategorized Apps` Panel & 1-Click Auto-Categorization:**
  - Scans all tracked apps across `This PC (Parent)` and all `Child` profiles, filters out apps already matched by global rules, and displays uncategorized used apps sorted by active usage duration right inside the top rule builder.
  - Includes **1-click `+ Auto-Categorize All Matched`**, individual **`+ Add`**, **`Change…`**, and **`Pick Category ↑`** actions, plus a **`+ Sync 16 Starter Categories`** button that merges all 16 starter categories and 280+ apps into existing rules without losing custom rules.
- **Expanded 16-Category & 280+ Windows Application Catalog (`src/data/appCatalog.ts`):**
  - Expanded starter categories from `9` to **`16`** (`Browser`, `Gaming`, `Education & Learning`, `Communication`, `Productivity & Office`, `Writing & Notes`, `AI & Assistants`, `Design & Creativity`, `Entertainment & Media`, `Audio & Music Production`, `Development`, `Finance & Business`, `Cloud & File Sync`, `Security & Privacy`, `Hardware & Peripherals`, `System & Utilities`).
  - Added **280+ curated Windows executables** covering family/kids games (Roblox, Minecraft, Fortnite, Valorant, Genshin, emulators), school/STEM apps (Anki, GeoGebra, Scratch, Duolingo, Zotero, SafeExamBrowser, MATLAB, RStudio), office suites, AI desktop apps (ChatGPT, Claude, Copilot, Ollama, LM Studio), creative suites, and utilities, plus keyword heuristic inference (`inferCategoryForApp`).

### Changed
- **Categories Tab Top Rule Builder & App-First Auto-Correlation (`src/pages/Categories.tsx`, `src/components/AutocompleteInput.tsx`):**
  - Moved the **New / Update Category Rule** builder to the top of the `Global Rules` card above the rules table.
  - Placed **Step 1 (Pick App / Advanced Regex)** before **Step 2 (Category Name)**; picking or typing an app automatically fills its correlated category (matching existing legacy rule names when applicable) or opens the Category dropdown if the app is custom.
  - Added a clickable `▾` dropdown toggle, `Showing X of Y` count header, `80`-item scrollable list, and `Used · <duration>` usage badges to `AutocompleteInput`.
- **Fast All-Time Range Queries (`src-tauri/src/store.rs`):**
  - Updated `days_between` to clamp from `end_key` backward so multi-decade ranges always include recent years, and optimized `compute_range_conn` with an indexed `MIN(starttime)` lookup to skip empty years prior to a device's earliest recorded event.
- **Pre-Launch vs. Public Stable Release Pipeline (`KEEP_RELEASE_HISTORY` in `scripts/publish-release.mjs`, `AGENTS.md`):**
  - Added `KEEP_RELEASE_HISTORY = false` (default during pre-launch stabilization) so `scripts/publish-release.mjs` excludes `CHANGELOG.md` from the public `treatacookie/RightFocus-Parent` repository (syncing only the 6 core legal/overview docs), squashes `treatacookie/RightFocus-Parent` `main` into a single clean root commit, and automatically prunes all older releases and Git tags so only the latest release and tag exist.
  - Flipping `KEEP_RELEASE_HISTORY = true` when declared public and stable enables sanitized public `CHANGELOG.md` syncing and preserves release/tag history going forward.

---

## [0.7.6] - 2026-11-07
### Added
- **Install & Pairing Clickwrap Consent Gates:**
  - **Parent NSIS Installer (`src-tauri/installer.nsi` + `src-tauri/license_terms.txt`):** Added a License & Authorized Use Agreement wizard page (`MUI_PAGE_LICENSE` with `MUI_LICENSEPAGE_CHECKBOX`) requiring an unticked checkbox to be ticked before installation proceeds (skipped automatically during `/S` silent background updates).
  - **Child Agent Setup Window (`child-agent/src/setup_ui.rs`):** Added an unticked `18x18` checkbox + clickable `604px` label (`"I am the parent/legal guardian or authorized owner of this PC and agree to the Terms of Use."`) on a widened `685px` dialog that keeps **Connect & Run in Background** / **Save & Run in Background** disabled until ticked, without drawing a Win32 white focus rectangle over the text.
  - **Child Profile Creation Form (`src/pages/ChildDevices.tsx`):** Added an unticked consent checkbox with a direct `Terms of Use ↗` link that must be ticked before **Create Profile & Generate Pairing Code** enables.
- **Version Number in Installer & Setup Titles:**
  - Added `v${VERSION}` to the Parent and Child NSIS installer `Name` and `FileDescription` headers (`RightFocus Parent v0.7.6` and `RightFocus Child Agent v0.7.6`) as well as the Child Agent Win32 setup window title bar and heading.

---

## [0.7.5] - 2026-11-07
### Added
- **Public Legal, Privacy & Security Documentation Suite:**
  - Added root [`LICENSE`](LICENSE) (standardized on the **MIT License**), [`PRIVACY.md`](PRIVACY.md) (100% local-first storage, E2EE Cloudflare Relay disclosure, COPPA/GDPR-K children's privacy notice), [`TERMS.md`](TERMS.md) (Authorized Parental & Device-Owner Use mandate and warranty disclaimer), [`SECURITY.md`](SECURITY.md) (cryptographic architecture and vulnerability disclosure policy), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md), and [`README.md`](README.md).
  - Added a **Legal, Privacy & Authorized Use** card on the `Support` page with an offline summary and hover-preview links to all legal/privacy documents.
  - Enhanced `scripts/publish-release.mjs` to automatically sync `README.md`, `LICENSE`, `PRIVACY.md`, `TERMS.md`, `SECURITY.md`, `THIRD_PARTY_NOTICES.md`, and `CHANGELOG.md` to the public release repository (`treatacookie/RightFocus-Parent`).

### Changed
- **Child Agent Wording, Authorized Use Notice & Uninstaller Guide:**
  - Replaced `"Connect & Hide Forever"` / `"Save & Hide Forever"` with `"Connect & Run in Background"` / `"Save & Run in Background"` in `RightFocus-Child.exe --setup` (`setup_ui.rs`) and `ChildDevices.tsx` to avoid heuristic AV / stalkerware false positives.
  - Added an explicit **Authorized Parental / Device-Owner Use Only** notice in the Child Agent setup dialog and Child Profile creation card, and documented the Child Agent uninstaller command (`"%LOCALAPPDATA%\Programs\rightfocus-child\Uninstall-RightFocus-Child.exe"`) in `ChildDevices.tsx`.
- **Cloudflare Relay Worker Security Hardening:**
  - Implemented constant-time string comparison (`constantTimeEqual`) for `X-Parent-Secret` and `device_token_hash` verification in `relay-worker/src/index.ts` and `src-tauri/src/relay_worker_bundle.js`.
  - Added a `2 MB` maximum payload size check on `POST /api/v1/push` to protect D1 storage quota.

---

## [0.7.4] - 2026-11-07
### Changed
- **Compact Inline Number Steppers in Settings:**
  - Replaced full-width `<input type="number">` bars and native browser spin arrows in `Tracking (This PC)` with compact horizontal setting rows and tactile `[ − | value | + ] sec` stepper controls (`54px` 4-digit cell with immediate `−`/`+` step persistence and direct keyboard input).
- **Independent Two-Column Stack Layout in Settings:**
  - Restructured `Settings` into two independent flex column stacks (`Tracking (This PC)` + `General & Updates` on the left; `Multi-Device Cloud Relay` on the right) with `align-items: start`.
  - Prevents the unconnected or expanded `Multi-Device Cloud Relay` pane from stretching the left column or pushing `General & Updates` off-screen.
- **Support Page Courtesy Attribution:**
  - Updated the `About RightFocus` card on the `Support` page (Option A) to credit ActivityWatch as the inspiration for core local activity tracking while distinguishing `RightFocus Parent`'s end-to-end encrypted multi-device child sync architecture.

---

## [0.7.3] - 2026-11-06
### Changed
- **Removed Unnecessary ActivityWatch & Community Edition References:**
  - Cleaned up all legacy `ActivityWatch` and `AW` comparisons across `TopApps`, `Settings`, `Categories`, `Data`, `Support`, and the JSON file import dialog.
  - Removed `(Community Edition)` from the version summary in `Settings`.
- **Refined `RightFocus Parent` vs `RightFocus` Branding Hierarchy:**
  - Updated the application title bar (`App.tsx`), window title (`tauri.conf.json`), system tray tooltip & menu (`tray.rs`), Support `About RightFocus Parent` card, and NSIS installer / Windows Control Panel `DisplayName` to `RightFocus Parent` to clearly distinguish it from the upcoming `RightFocus Solo` edition.
  - Preserved general `RightFocus` naming in shared feature descriptions (such as the unlimited history policy, autostart toggle, and creator support section).

---

## [0.7.2] - 2026-11-06
### Fixed
- **Child Agent Silent Auto-Update Race Condition & Lifecycle Hardening:**
  - **Inverted Shutdown Sequence & Explicit Mutex Release:** Updated `child-agent/src/updater.rs` and `src-tauri/src/updater.rs` to flush pending batches (`flush_pending_batches_before_exit()`) and checkpoint SQLite (`flush_and_checkpoint_db()`) *before* spawning the NSIS installer, explicitly release `Local\RightFocusChildAgentSingletonMutex` via `release_single_instance_mutex()`, and immediately terminate via `std::process::exit(0)` after spawning.
  - **Anti-Virus-Safe NSIS `EnsureChildClosed` Wait Loop:** Added `EnsureChildClosed` to `child-agent/installer.nsi` using non-invasive `FileOpen` polling (`24 x 250ms = 6s`), a graceful `.shutdown-signal` handshake file, and a `Rename ... .exe.old` fallback so `RightFocus-Child.exe` is never skipped during silent or manual updates—even when upgrading from an older `v0.6.1` child agent. Hardened `EnsureParentClosed` in `src-tauri/installer.nsi` with the same silent retry loop.
  - **Resilient Mutex Acquisition with Retry Backoff:** Updated `acquire_single_instance_mutex()` in `child-agent/src/main.rs` to retry every `250ms` for up to `12 seconds` (`48` attempts) when launched silently, after an update (`--updated`), or after interactive re-pairing, properly closing duplicate handles via `CloseHandle`.
  - **Eliminated Runtime Registry Touching in Child Agent:** Removed legacy `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` registry API calls from `register_child_autostart()` in `child-agent/src/main.rs` to maintain 100% antivirus heuristic cleanliness.
  - **Panic-Proof Worker Supervisors & Ring-Buffered Diagnostic Log:** Wrapped Sync Pusher, Silent Updater (now checking every 2 hours), AFK Watcher, and Foreground Window Watcher loops in `std::panic::catch_unwind` recovery loops, and added a 256 KB ring-truncated diagnostic log at `%APPDATA%\rightfocus-child\child-agent.log`.

---

## [0.7.1] - 2026-11-05
### Fixed
- **Timeline Zoom Slider Height & Baseline Alignment:**
  - Adjusted `.zoom-slider-margin-wrap` padding to `paddingTop: 8, paddingBottom: 30`, accounting for the 30px horizontal time axis (`00` to `23`) at the bottom.
  - Clamped the slider track height to strictly 182px (spanning from $y=8\text{px}$ to $y=190\text{px}$), exactly matching the chart's plotting grid.
  - At default unzoomed state, the top handle (`▲`) sits flush with the `60m` top dotted line, and the bottom handle (`▼`) rests flush with the `0m` baseline dotted line without intruding into the hour labels.
- **Harmonized 15-Minute Slider Scale Markings:**
  - Updated slider scale items from 10m intervals to 15m intervals (`60m`, `45m`, `30m`, `15m`, `0m`).
  - Tuned scale padding to `padding: 4px 0 26px 0` to vertically center each label directly on its corresponding chart gridline.
- **Chart Axis Text Legibility & Theme Contrast:**
  - Replaced Recharts default `#666` fill (1.94:1 contrast) with `fill: 'var(--text-dim)'` (`#9aa0b0`, 5.14:1 contrast) on `<XAxis>` and `<YAxis>`, and enforced it in CSS via `.recharts-cartesian-axis-tick text`.
  - Chart horizontal hour markings and vertical minute readings now share the exact same clean brightness and visual hierarchy as the slider scale.

---

## [0.7.0] - 2026-11-05
### Added
- **24-Hour Compact Chart Notation for Dashboard:**
  - Updated Dashboard chart horizontal axis to display compact 2-digit hour integers (`00`, `01`, `02`, ..., `23`), removing minute clutter for daily overview.
  - Removed dummy trailing `24:00` placeholder slot so all 24 hour slots distribute evenly across 100% of the chart container width.
- **Clock Notation for Timeline Chart:**
  - Timeline chart renders strict clock notation (`00:00` to `23:00`) terminating cleanly at `23:00`.
- **Zoom & Drag Affordance Hints:**
  - Added subtle `(↕ Zoom: scroll / slider · Drag: click & pan)` interaction hints to chart headers.
  - Added tactile handle grip styling and hover cues to `ZoomSlider`.
- **Comprehensive AFK (Away From Keyboard) Definitions:**
  - Explicitly labeled and defined AFK in the custom Timeline tooltip (`AFK (Away From Keyboard)`, `Idle: ...`, and `System idle — no keyboard or mouse activity`).
  - Labeled `AFK (Away From Keyboard)` in the Timeline legend swatch.
  - Added AFK idle detection FAQ entry in Support page and descriptive label in Settings.
- **Warm Apricot Calendar Heatmap (Option B):**
  - Re-engineered empty 0h day cells with a crisp `1.5px solid #828a9e` border on recessed `#12141a` background (4.2:1 contrast against dark cards), ensuring empty days remain distinctly framed.
  - Introduced Option B calibrated 4-level active heat ramp at constant $25^\circ$ brand hue: Warm Apricot `#F5B88B` ($L=75\%$) $\to$ Honey Apricot `#F2A066` ($L=67\%$) $\to$ Warm Tangerine `#EE883F` ($L=59\%$) $\to$ Peak Brand Orange `#E9711C` ($L=51\%$).
  - Updated legend labels to `less (0h)` and `more (peak)`.

### Fixed
- **Chart Grid Line Contrast & Boundary Collision:**
  - Tuned CartesianGrid strokes to use `#646c82` (opacity 0.85, dash 3 3) for inner lines, providing clean contrast against dark panels and grey AFK bars without visual noise.
  - Fixed Recharts grid DOM array mapping so outer perimeter frame uses crisp `#b0b8c8` dotted lines without solid axis line overwrite.

---

## [0.6.1] - 2026-11-04
### Added
- **1m & 2m Transmit Intervals for Child Devices:**
  - Added `1 minute (Fastest / Near Real-Time)` and `2 minutes` options to child transmit interval settings.
  - Adjusted backend store floor from 5m down to 1m so rapid intervals pass through seamlessly to child pairing keys and Cloudflare Relay configs.
  - Adapted child device online status tolerance in the UI to dynamically scale with rapid 1m/2m heartbeat intervals.
- **Dynamic Version in System Tray Tooltip:**
  - System tray icon hover tooltip now dynamically includes the exact application version: `RightFocus v<version> — Tracking Active` (or `Tracking Paused`).

### Fixed
- **Windows Control Panel Installation Size & Path:**
  - Integrated standard NSIS `${GetSize}` in installer to dynamically measure installed disk footprint (~7.16 MB) and register `EstimatedSize` (DWORD in KB), `InstallLocation`, `URLInfoAbout`, and `HelpLink` in `HKCU\...\Uninstall\RightFocusParent`, ensuring Programs and Features displays proper size information.
- **Live Auto-Updating for Dashboard & Timeline Charts:**
  - Added a 2-second live refresh loop to the Timeline tab for today's activity, allowing ongoing local tracking bars and elapsed active time to grow live on screen while watching.
  - Accelerated background Cloudflare Relay sync loop from 120s down to 15s when remote children are present.
  - Emitted `"sync:ingested"` upon remote batch ingestion and manual "Pull Latest Now", instantly triggering Dashboard and Timeline charts to re-query SQLite without user interaction.

---

## [0.6.0] - 2026-11-03
### Fixed
- **Timeline Chart Floating Tooltip Cursor Overlap & Vertical Transition Glitch:**
  - **Column-Anchored Threshold:** Determined left-alignment dynamically by evaluating whether an entire hour column cannot fit a full 300px tooltip on the right; for that column and all columns to its right, tooltips consistently align to the left, completely eliminating flapping between segments with different title lengths.
  - **Native CSS Transform Right-Edge Anchoring:** Anchored left-aligned tooltips at `clientX - 14px` with `transform: translateX(-100%)`. The browser compositor natively shifts the box leftwards by 100% of its own width in the exact same layout pass, completely eliminating the 1-frame stale `offsetWidth` lag and left-anchor visual snapping when transitioning vertically between wide and narrow segments.
  - **Top-Edge Hand Cursor Alignment:** Aligned the top edge of the tooltip directly to the hand cursor's tip (`clientY`), clamped inside viewport bounds so it never clips off-screen or floats unnaturally high above the hand cursor.
  - **Symmetrical 14px Margin:** Maintained an exact 14px horizontal margin between the cursor and the tooltip box edge in both orientations.

### Changed
- **Robust Interactive Test Script:** Updated `npm run test:parent` and `npm run test:windows` to resolve full absolute executable paths before delegating to Windows Explorer, ensuring reliable interactive window launches across all terminals.

---

## [0.5.3] - 2026-11-02
### Fixed
- **Kaspersky System Watcher Heuristic False Positive (`PDM:Trojan.Win32.Generic`):**
  - **Windows Startup Folder Migration:** Switched autostart persistence mechanism for both Parent and Child from raw `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` registry writes to the official Windows Startup folder (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\RightFocus.lnk` / `$SMSTARTUP`). Applications no longer touch the Windows Registry at startup, completely eliminating behavioral persistence flags.
  - **Removed Inter-Process `SendMessage` in Installer:** Replaced `FindWindow` and `SendMessage` (`WM_CLOSE`) routines in NSIS scripts with standard non-invasive file-lock checking (`FileOpen`).
  - **Eliminated Solid Compression:** Switched NSIS compression from `/SOLID lzma` to standard `/FINAL lzma` to prevent monolithic temporary directory unpacking into `%TEMP%`.

---

## [0.5.2] - 2026-11-02
### Fixed
- **Child Agent Reboot & Wi-Fi Zero Data Loss:**
  - **State-Driven Outbox:** Migrated local telemetry queue from a timestamp-watermark pattern (`updated_at > sync_watermark`) to an immutable state-driven outbox (`synced INTEGER NOT NULL DEFAULT 0`). Guarantees zero data loss even when Windows time service steps system clocks backward upon boot NTP synchronization.
  - **Ongoing Pulse Extension Re-Queue:** When an ongoing active window heartbeat is extended, `synced` is reset to `0`, ensuring completed sessions are synced with their full duration.
  - **Fast Boot Reconnect Loop:** Replaced single 12-second startup push attempt with an adaptive boot loop that tests every 5 seconds (up to 12 attempts) until Wi-Fi / DHCP connects, and backs off to 30 seconds upon network interruption.
  - **SQLite WAL Durability:** Enabled `PRAGMA wal_autocheckpoint = 100`, passive WAL checkpointing upon batch sync, and pre-termination WAL checkpointing prior to silent auto-update restarts.

---

## [0.5.1] - 2026-11-02
### Fixed
- **Kaspersky Antivirus Heuristic False Positive (`PDM:Trojan.Win32.Generic`):** Completely removed intrusive `taskkill /F /T` process killing from both Parent and Child NSIS installer scripts. Replaced with non-invasive file-lock checking (`FileOpen ... "a"`) and graceful `WM_CLOSE` window messages.
- **Embedded Windows PE Version Metadata in NSIS Installers:** Added `VIProductVersion`, `CompanyName` (`TreatACookie`), `ProductName`, `FileDescription`, and `LegalCopyright` resource metadata to both NSIS installer scripts.
- **Removed Direct Registry Startup Injection:** Installer no longer writes directly to `CurrentVersion\Run`; Windows startup registration is cleanly managed by `RightFocus-Parent.exe`'s own internal settings on launch.

### Changed
- **Streamlined Standalone Release Directory:** Simplified release output hierarchy by keeping standalone unpacked executables (`RightFocus-Parent.exe`, `RightFocus-Child.exe`, `WebView2Loader.dll`) directly in `target/release/`, removing redundant `unpacked/` subfolder.

---

## [0.5.0] - 2026-11-02
### Added
- **1-Click Automated Cloudflare Cloud Relay:** Complete zero-copy-paste deployment engine using Cloudflare OAuth PKCE authorization flow on local callback port `8976` (or Cloudflare API Token). Automatically provisions private D1 database, executes encrypted schema, bundles and uploads relay worker, creates random 256-bit AES-GCM Master Parent Secret, and verifies end-to-end connectivity.
- **Support for Multi-Identity Cloudflare Logins:** Cloudflare configuration screen clearly highlights all supported login methods (GitHub, Google, Apple, Enterprise SSO, and Email/Password) and clarifies that community users need zero prior Cloudflare setup or credit cards.
- **Relay Disconnect & Reset:** Added one-click `Disconnect Relay` button in Settings to purge saved Cloudflare relay URL and Master Secret, returning to local-only tracking cleanly.

### Changed
- **Architecture & Build Hierarchy Unification:** Fully eliminated the separate Family edition and unified the codebase into a single public community edition. Streamlined output paths so unpacked binaries sit directly in `target/release/unpacked/` and production installers sit in `target/release/bundle/nsis/`.
- **Simplified Build & Publish Scripts:** Streamlined `scripts/build-all.mjs` and `scripts/publish-release.mjs` to target single public releases (`treatacookie/RightFocus-Parent`).

---

## [0.4.0] - 2026-11-01
### Added
- **Adaptive Pairing Settings GUI on Double-Click:** Double-clicking `RightFocus-Child.exe` interactively opens the setup dialog even when already paired, displaying active profile details and allowing pairing code updates.
- **Embedded Windows PE Version & Icon Metadata:** Integrated `winres` in `child-agent/build.rs` to embed full Windows Resource metadata (Company: `TreatACookie`, Product: `RightFocus Child Agent`, Legal Copyright, Version, and Application Icon) with direct MinGW GCC linker support, resolving antivirus false positives.

### Changed
- **Silent Windows Autostart Separation:** Windows boot autostart and silent background updater invoke `RightFocus-Child.exe` with `--silent`, running completely invisibly without pop-ups.
- **Uninstaller AppData Cleanup:** `Uninstall-RightFocus-Child.exe` now recursively purges `%APPDATA%\rightfocus-child` (removing `pairing.json` and `child-buffer.db`), ensuring subsequent installations behave cleanly as fresh installs.

---

## [0.3.2] - 2026-11-01
### Changed
- **Modernized TypeScript Config:** Removed deprecated `baseUrl` in `tsconfig.json` and converted path mappings (`@shared/*` and `@renderer/*`) to relative paths (`./src/...`), eliminating deprecation warnings and ensuring forward compatibility with TypeScript 7.0+.

---

## [0.3.1] - 2026-11-01
### Added
- **Unified Child Agent:** Unified `RightFocus-Child.exe` across both Public and Family editions into a single universal binary with zero baked-in secrets, enabling silent background auto-updates from public releases without requiring GitHub authentication tokens.
- **Permanent Bug Tracker (`BUGS.md`):** Established structured lifecycle workflow for reporting and tracking bugs from backlog to verification and release.

### Fixed
- **Win32 Accelerator Mnemonic Bug:** Fixed issue where `"Verifying pairing code & saving configuration…"` rendered an extraneous underscore (`_saving`) by adding `SS_NOPREFIX` and replacing `&` with `and` in `setup_ui.rs`.
- **Child Setup Dialog Text Clipping:** Widened the setup window from 545px to 585px so instruction text `"Paste the Pairing Code (RFP-...) generated in RightFocus Parent -> Child Devices:"` displays without clipping `Devices:`.
- **Relay URL Pairing Code Embedding:** Ensured pairing codes generated by Parent always explicitly include the relay endpoint URL, ensuring universal plug-and-play child pairing.

---

## [0.3.0] - 2026-11-01
### Added
- **Dedicated Unpacked Test Binaries:** Output unpacked standalone binaries under `target/release/unpacked/{public,family}/` matching release bundle names for fast local testing without running installers.
- **Clean Compiler Output:** Automated cleanup of loose root `.exe` binaries from `target/release/` to prevent ambiguous editions.

### Fixed
- **Multi-Monitor DPI Sizing Bug:** Fixed issue where the Parent window was sized before moving across monitors with differing DPI scale factors (150% to 100%), which caused the window to shrink down to 960x516. Position is now applied before sizing.
- **Window Exit Event Guard:** Restored `api.prevent_exit()` on Tauri `RunEvent::ExitRequested` to prevent premature process termination when secondary dialogs close.

---

## [0.2.2] - 2026-10-31
### Added
- Multi-child tracking support with active profile dropdown switcher in Parent top navigation.
- Cloudflare Worker Relay support with AES-256-GCM client-side encryption and SQLite store-and-forward queue.
- Windows autostart registration by default for both Parent and Child.

---

## [0.2.1] - 2026-10-31
### Added
- Initial pure native Rust Child Agent (`child-agent/`) with zero Chromium/WebView runtime footprint (~4 MB RAM).
- One-time Win32 setup pairing dialog for Child Agent.

---

## [0.1.0] - 2026-10-30
### Added
- Initial RightFocus Parent application with Tauri v2, React 19, Recharts, and local SQLite event storage.

