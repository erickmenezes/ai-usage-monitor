# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Language

Comments, user-visible strings, error messages, and docs are in **English**. Keep that standard when editing.

## Commands

The collector is a single Python script with no external dependencies (stdlib only), at `cli/usage_monitor.py`. Installed as `ai-usage` (symlink `~/.local/bin/ai-usage` → `cli/usage_monitor.py`).

```bash
python3 cli/usage_monitor.py doctor    # check the setup (Claude profiles, Codex CLI, Cursor)
python3 cli/usage_monitor.py once      # one reading as text; --json for JSON
python3 cli/usage_monitor.py watch     # open the curses TUI (--interval N, --alert N)
```

There is no test suite, linter, or build for the Python script — it runs directly.

### Tauri widget (`widget/`)

On **Windows**, the build must run on the Windows filesystem (cargo fails under `\\wsl.localhost`) — it does not compile from WSL. Flow (PowerShell, in the synced Windows workspace):

```powershell
npm install
npm run dev      # dev
npm run build    # release: .exe + NSIS installer in src-tauri\target\release\bundle\nsis\
```

On **macOS**, the same `npm` flow builds natively (requires Xcode CLT, Rust, Node); `npm run build` produces the `.app` in `src-tauri/target/release/bundle/macos/` and a `.dmg` in `.../bundle/dmg/`.

Icons: `npx tauri icon path/to/icon.png` (`icons/tray-macos.png`, the menu-bar template icon, is maintained by hand).

## Architecture

### Python collector (`cli/usage_monitor.py`) — credential setup + terminal dashboard

Registers the credentials that both collectors read, and renders the terminal dashboard. Flow:

- **Data model:** dataclasses `Provider` (name, account, plan, email, `standby`, list of `Meter`, `error`) and `Meter` (label, percent, reset_at, used, limit). Serialized via `asdict` for `--json`.
- **`collect_all()`** fans out with a `ThreadPoolExecutor` over: each Claude profile in `~/.config/ai-usage-monitor/claude/*/`, plus Codex and Cursor. Each `collect_*` **captures its own exceptions** and returns a `Provider` with `.error` filled in — it never propagates. Then `mark_standby()` flags `◉ STANDBY` on the Claude accounts that are not the one in use. The signal is the CLI's `.claude.json` (`oauthAccount.emailAddress`), read from **every environment on the machine, not just the local one** — Windows and WSL keep separate copies (`claude_config_sources()` reaches into the running WSL distros from Windows via `\\wsl.localhost`, and into the Windows profiles from WSL via `/mnt`; macOS has no second side). Custom `CLAUDE_CONFIG_DIR` setups keep their copy *inside* the config dir, so every `~/.claude*` dir is scanned too (`custom_dir_claude_configs()`), locally and across environments. An environment's freshness is the newest of its `.claude.json` (rewritten on session events) **and its `history.jsonl`** (appended on every prompt) — a long-running session keeps the latter fresh while the config goes untouched; the freshest environment names the session in use. Copies within `CLAUDE_CONFIG_TIE_SECONDS` of the newest count as in use too — a CLI open on each side means both accounts are burning quota — and anything older than `CLAUDE_SESSION_SECONDS` is dropped as stale. When no `.claude.json` names a known account (usage driven from claude.ai or the desktop app), it falls back to `session_active()`: an account whose 5h window already rolled over cannot be the one burning quota. When every account looks active — or none does — nothing is flagged.
- **Credential setup:** `claude-login`, `claude-add` (`--config-dir` copies the login of a given Claude Code config dir, reaching its Keychain entry on macOS), `claude-list`, `cursor-cookie`, `cursor-admin`. The widget's accounts view (`src-tauri/src/accounts.rs`) registers credentials too — both write the same store, so keep the file formats in sync; the Python commands remain the headless path.
- **Claude:** OAuth with automatic token refresh (`refresh_claude` renews when under 2 min remain), reads `oauth/usage` and `oauth/profile`. Multi-account: profiles isolated in subdirectories with `.credentials.json`.
- **Credential mirroring (`ensure_fresh_claude` / `claude.rs::ensure_fresh`):** a profile registered from an existing Claude Code login is a *copy* of a session the CLI still owns, and the token endpoint **rotates the refresh token on every use** — whichever side refreshes first leaves the other holding a token the server has dropped, and that copy is dead for good (`invalid_grant`). The account in daily use in the CLI loses that race almost every time, which is why it had to be registered again by hand. So each profile records where it came from in `source.json` (`{"source": "keychain:<service>" | "file:<path>", "email": …}`) and the source is the authority: when the cached token nears expiry the source's token is **adopted** if still valid (no refresh, nothing to race), and a rejected refresh falls back to refreshing from the source's live token. The recorded `email` guards identity — a config dir since logged into another account (per its `.claude.json`) is never adopted, so a profile cannot silently change owner. Profiles from `claude-login` own their login and record no source, keeping the plain snapshot behavior.
- **Codex:** tries the `app-server` via JSON-RPC over stdio (`codex_live`); on failure falls back to the local session cache (`codex_cached` reads the last `token_count` in `~/.codex/sessions/*.jsonl`) and flags the downgrade in `details`. `codex_bin()` works around PATH: it ignores `/mnt/` shims (Windows) and looks up the Linux binary via nvm.
- **Cursor:** two methods in `cursor.json` — `admin_key` (team admin API, preferred) or `dashboard_cookie` (internal dashboard endpoint, may break if Cursor changes it). The team dashboard divides request units by 4 (`request_scale`).

### Rendering

- `plain()` — text output for `once`.
- `tui()` — curses TUI with a **background fetch thread** (the draw loop never blocks; spinner while fetching). Two layouts: cards (2 columns if width ≥96) and `draw_compact_tui` (aligned list) for small windows. Uses synchronized output DEC 2026 (`\x1b[?2026h/l`) to compose without tearing, and a `redrawwin` on resize to clear artifacts.
- **Alerts:** `alert_meters` notifies once as a limit rises through each level in `load_alert_thresholds()` (config.json `alert_thresholds`, default `[80, 90, 95, 98, 100]`; `--alert N` overrides with a single level, `--alert 0` disables). It keeps a per-meter high-water mark and re-arms a level only after usage falls `ALERT_REARM_MARGIN` points below it, so a meter parked on a boundary is not re-announced every refresh. `notify_windows` fires a toast via `powershell.exe` (WinRT); no-op outside WSL. The widget mirrors this in `checkAlerts` (`widget/src/main.js`), reading the same thresholds through the Rust `alert_thresholds` command.

### Tauri widget (`widget/`)

Native Tauri v2 app (Windows: WebView2; macOS: WKWebView) mirroring the TUI's compact mode.

- **Native collector (`src-tauri/src/collector/`):** a Rust port of the Python collector — `claude.rs` (OAuth refresh + usage/profile), `codex.rs` (JSON-RPC against the `app-server`; on Windows via `codex.cmd` with `CREATE_NO_WINDOW`, on Unix via `find_codex()` mirroring Python's `codex_bin` because GUI apps get a minimal launchd PATH; falling back to the session cache), `cursor.rs` (admin_key/dashboard_cookie), `date.rs` (ISO-8601 without `chrono`), `config.rs` (store in `~/.config/ai-usage-monitor/`; 0600/0700 on Unix writes). It serializes exactly the same JSON as Python, so the frontend serves both. **There is no WSL bridge** — the app is self-contained. `--probe` prints the collection and exits, for diagnosis without the GUI.
- **Per-platform config:** `tauri.conf.json` is shared; Tauri merges `tauri.windows.conf.json` (NSIS) or `tauri.macos.conf.json` (app/dmg, `macOSPrivateApi` for the transparent window) over it. macOS-specific behavior in `main.rs` is `cfg(target_os = "macos")`-gated: `ActivationPolicy::Accessory` (no Dock icon), visible-on-all-workspaces, template tray icon.
- **Accounts view (`src-tauri/src/accounts.rs`):** `a`/`⚙` opens in-widget account management. Detection is metadata-only: macOS Keychain services `Claude Code-credentials[-<hash>]` (`hash` = first 8 hex of sha256 of the config dir path; entries are reverse-mapped to `~/.claude*` dirs and labeled with the path) plus `~/.claude*/.credentials.json` files; a file whose dir also has a Keychain entry is hidden (Keychain wins), as are sources whose logged-in account (from the dir's `.claude.json`) is already registered. The secret is only read on Add (macOS permission prompt), then the account is identified via the OAuth profile API, deduplicated by email, and registered under the email's local part, with the chosen source recorded in `source.json` (see *Credential mirroring*) — an Add that lands on an already-registered account keeps the existing profile but re-points its source, so re-adding repairs a profile that lost the refresh race. Commands: `detect_accounts`, `add_claude_account`, `remove_claude_account`, `save_cursor_config`, `remove_cursor_config`. Unconfigured providers (Codex without the CLI, Cursor without a key) are hidden from the main panel by the frontend.
- **Two implementations of the same contract:** when changing the shape of `Provider`/`Meter`, update the Python (`cli/usage_monitor.py`) and the Rust (`collector/mod.rs`) together. The same goes for user-visible meter labels and `details` strings, so both surfaces read alike.
- **Frontend (`src/main.js`, `src/index.html`):** vanilla JS, no framework, `withGlobalTauri`. Replicates the TUI's logic (per-provider colors, per-level alert latch). Tauri commands: `fetch_usage` (async, otherwise it freezes the UI), `hide_to_tray`, `frontend_ready`, `alert_thresholds` (the notification levels from config.json).
- **Window:** starts hidden (avoids the white flash), borderless, always-on-top, out of the taskbar, repositioned to the bottom-right corner on every show (no position persistence). Tray: left click toggles, right → Quit. Autostart and notifications only in release builds.

## Security

Tokens/cookies/keys never appear in the dashboard or in process arguments. Config directories `0700`, credential files `0600` (see `ensure_private_dir`/`write_private_json`). Never copy credentials into chats, issues, or commits.
