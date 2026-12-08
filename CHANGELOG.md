# Change Log

All notable changes to the "net-core-scaffolding" extension will be documented in this file.

## [0.0.28] - 2026-12-08

### Security
- Fixed 6 dependency vulnerabilities (1 critical, 1 high, 4 moderate) in the build and test tooling:
  - `cross-spawn` 6.0.6/7.0.6 to 6.0.10/7.1.2 - command and argument injection on Windows (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f, critical); used by `eslint`, `npm-run-all` and `c8`
  - `minimatch` 11.0.5 to 11.0.12 - quadratic compile time, `escape()` mismatch and pattern-cache memory exhaustion (GHSA-cf2h-pxjq-68xw, GHSA-c859-jr93-m5j4, GHSA-hqmv-qgp3-jx75, high)
  - `glob` 14.0.4 to 14.0.9 - `ignore` pattern brace-expansion limit and absolute-`ignore` bypass (GHSA-qxr8-q827-836c, GHSA-c6wh-w8c3-cv3g, moderate); this affected `@vscode/test-cli`, `mocha`, `c8` and `test-exclude`
- **✅ VERIFIED**: Zero vulnerabilities detected (`npm audit`). None of these packages are bundled into the extension

### Development
- Added an automated test suite (`npm test`) that runs against the real shipped code: unit tests for the scaffolding/publishing helpers, smoke tests that load the bundled extension in VS Code and check every contributed command is registered, and packaging checks on the `.vsix` contents
- Moved the VS Code-independent helpers from `extension.ts` into `helpers.ts` so they can be unit tested. No functional changes
- Added a `pre-push` git hook (`.githooks/`, enabled automatically by `npm install`) that runs the test suite before every push
- Upgraded `@vscode/test-electron` to 3.1.0 so tests can launch VS Code 1.110+ on macOS

## [0.0.27] - 2026-11-06

### Security
- Fixed 17 dependency vulnerabilities (1 critical, 2 high, 13 moderate, 1 low) in the build and packaging tooling:
  - `shell-quote` 1.9.0 to 1.12.0 - `quote()` command injection via a line terminator after a `{ comment }` token (GHSA-pqg4-j6r4-53mv, critical)
  - `@azure/msal-node` 6.0.1 to 7.2.0 (via `@azure/identity` 4.14.1, a `@vscode/vsce` dependency) - authorization code flow could disclose parameters to an attacker-controlled endpoint (high)
  - `glob` 10.5.0/11.1.0/13.0.6 to 14.0.4 - AbortSignal cancellation bypass allows filesystem traversal after timeout (moderate); this affected `@vscode/test-cli`, `mocha`, `c8` and `test-exclude`
  - `minimatch` 9.0.9/10.2.6 to 11.0.5 - DoS via globparts amplification (moderate); this affected `@typescript-eslint/*` and `@vscode/vsce`
  - `qs` 6.16.0 to 6.17.1 - `stringify` DoS with `arrayFormat: 'comma'` (GHSA-6pq8-jhm2-2vcw, moderate)
  - `serialize-javascript` 7.1.2 to 7.1.4 - XSS via unescaped `</script` (GHSA-m5mm-p8h7-m29v, low)
- **✅ VERIFIED**: Zero vulnerabilities detected (`npm audit`)

### Changed
- The `glob` dependency was bumped to `^14.0.2`, and `overrides` now pin patched `glob`, `minimatch`, `serialize-javascript` and `shell-quote` releases. No functional changes to the extension itself - the bundled code is identical to 0.0.26

## [0.0.26] - 2026-10-04

### Security
- Fixed 15 dependency vulnerabilities (12 high, 3 moderate) in the build and packaging tooling:
  - `braces` - stack-exhaustion DoS through deeply nested patterns (GHSA-vfj7-8cjw-p6xm). No patched release exists, so it was removed from the dependency tree by upgrading `@vscode/test-cli` to 0.0.15 and `@vscode/vsce` to 4.0.0
  - `undici` - DoS, response splitting, cross-user cookie disclosure and TLS certificate validation bypass (GHSA-3wwx-pv8p-q78v, GHSA-w293-vg96-wgc3, GHSA-2jfj-6hjv-fm6j and 7 others); removed from the dependency tree by the `@vscode/vsce` 4.0.0 upgrade
  - `fast-uri` - host confusion, SSRF and authority injection (GHSA-5jgf-p345-68v8, GHSA-f65p-4m7j-42xc, GHSA-fph4-wmhf-6fwf, GHSA-jqff-g426-hqxp, GHSA-qw65-cvwx-89v3, GHSA-hrr3-gc8f-f4qj); removed from the dependency tree by the `@vscode/vsce` 4.0.0 upgrade
  - `markdown-it` - quadratic-time DoS with `linkify: true` (GHSA-253c-mchw-3w2r); removed from the dependency tree by the `@vscode/vsce` 4.0.0 upgrade
  - `js-yaml` to 4.3.2 - unbounded CPU use for empty merge sources (GHSA-2883-xcg3-v3hh)
  - `qs` to 6.16.0 - array-limit bypass and DoS via attacker-controlled `isBuffer` (GHSA-x5fp-wj9c-mxmx, GHSA-4mjr-xmp4-gh2g)
- **✅ VERIFIED**: Zero vulnerabilities detected (`npm audit`)

### Changed
- Building and packaging the extension from source now requires Node.js 22 or newer (required by `@vscode/vsce` 4.x and `@vscode/test-cli` 0.0.15). No functional changes to the extension itself - the bundled code is identical to 0.0.25

## [0.0.25] - 2026-08-08

### Changed
- **Dynamic build configuration dropdown** - "Publish to Folder" and "Publish to IIS..." now read the available build configurations from the project's `.csproj` (`<Configurations>Debug;Release;Staging</Configurations>`, etc.) instead of a hardcoded `Debug`/`Release` list, so any custom configuration a project declares is selectable
  - Falls back to `Debug`/`Release` when a project doesn't declare `<Configurations>`, matching the .NET SDK's own default and preserving existing behavior for every project that doesn't customize it

## [0.0.24] - 2026-08-08

### Fixed
- **SSH publish: file copy failures on in-process hosted apps** - `app_offline.htm` alone doesn't reliably release file locks for apps using in-process hosting (the .NET default since Core 3.0), since the app's DLLs are loaded directly into the `w3wp.exe` worker process rather than a separate process `app_offline.htm` can just kill. Deploys could fail with `scp: dest open "...": Failure` on a subset of DLLs still held open by the running app.
  - The deploy now explicitly stops the target application pool and polls `Get-WebAppPoolState` until IIS actually reports it `Stopped` (up to 30s) before copying files, instead of a fixed 2-second guess
  - The app pool is explicitly started back up after the copy completes (replacing the previous best-effort `Restart-WebAppPool` safety net)

## [0.0.23] - 2026-08-08

### Fixed
- **CRITICAL**: Fixed a regression from 0.0.22 that broke SSH + PowerShell publishing entirely on macOS. The new `ControlMaster` connection-reuse socket was placed under `os.tmpdir()`, whose deeply-nested per-process path (e.g. macOS's `/var/folders/.../T/`) combined with OpenSSH's own `%C` hash and random suffix exceeded the ~104-byte Unix domain socket path limit, so every `ssh`/`scp` call failed with `unix_listener: ... too long for Unix domain socket`. The control socket now lives under `/tmp` on macOS/Linux, verified against the OS's actual socket path limit (not just the unexpanded template string, which is how this slipped through in 0.0.22).

### Security
- Fixed 4 high severity dependency vulnerabilities via `npm audit fix` and updated `overrides` pins:
  - `brace-expansion` - DoS via exponential-time/unbounded expansion (GHSA-3jxr-9vmj-r5cp, GHSA-mh99-v99m-4gvg, GHSA-rgw5-rvv9-x895)
  - `fast-uri` to 3.1.5+ - host confusion via backslash authority delimiter / failed IDN canonicalization (GHSA-v2hh-gcrm-f6hx, GHSA-7p8r-x3mc-p8w7, GHSA-4c8g-83qw-93j6)
  - `js-yaml` to 4.3.1+ - quadratic CPU consumption in `!!omap` resolution (GHSA-5p4m-2wfm-xmqj)
  - `undici` to 7.29.0+ - response desynchronization, cross-user cache/cookie disclosure, CRLF injection (GHSA-8xcm-r25x-g524, GHSA-4cwx-7wf7-3272, GHSA-m8rv-5g2x-5cg5, GHSA-jr45-8vmc-qm54, GHSA-v3r7-h72x-cjcm)
- **✅ VERIFIED**: Zero vulnerabilities detected (`npm audit`)

## [0.0.22] - 2026-08-08

### Changed
- **Faster SSH + PowerShell publishing** - the SSH deploy method now reuses a single multiplexed SSH connection (`ControlMaster`/`ControlPersist`) across every step of a deploy instead of opening a new connection per command, copies the whole publish output in one `scp` invocation instead of one per top-level file/folder, and enables `scp`/`ssh` compression (`-C`)
  - Still does a full copy every deploy (no delta/incremental sync yet) — that remains a known limitation

## [0.0.21] - 2026-08-08

### Added
- **SSH + PowerShell IIS publishing** - New deployment method for publishing from macOS/Linux to a Windows IIS server without requiring the Windows-only Web Deploy (msdeploy) client
  - New profile type (`*.iisssh.json` in `Properties/PublishProfiles/`) alongside existing `.pubxml` profiles, selectable from the same "Publish to IIS..." command
  - Key-based SSH authentication only (no password auth over SSH)
  - Deploys by building locally with `dotnet publish`, taking the app offline via `app_offline.htm` (ASP.NET Core Module unloads just that app), copying files with `scp`, bringing the app back online, and recycling the target application pool via PowerShell's `WebAdministration` module
  - Local publish output is cleaned up automatically after each deploy
  - Deploy progress and command output stream to a new "IIS SSH Publish" output channel
- **In-product SSH setup guide access** - New "IIS Publish: Open SSH Setup Guide" command opens the bundled setup guide in a Markdown preview from the Command Palette anytime; it also offers to open automatically (via a "View Setup Guide" button) the first time you create a new SSH profile
- See [IIS-PUBLISH-GUIDE.md](IIS-PUBLISH-GUIDE.md) for full Windows-side OpenSSH Server setup, covering the `ssh-agent`/`sshd` distinction, admin-account `administrators_authorized_keys` requirements, and the ASP.NET Core Hosting Bundle prerequisite

### Changed
- Renamed the "Publish to IIS (Web Deploy)" command to **"Publish to IIS..."** since it now covers two deployment methods, not just Web Deploy

## [0.0.20] - 2026-07-07

### Security
- **CRITICAL**: Fixed `shell-quote` vulnerability (CVE-2026-9277)
- **HIGH**: Fixed `form-data` vulnerability (CVE-2026-12143)
- **HIGH**: Fixed `linkify-it` vulnerability (CVE-2026-48801)
- **HIGH**: Fixed `tmp` vulnerability (CVE-2026-44705)
- **HIGH**: Fixed `undici` vulnerabilities (CVE-2026-9697, CVE-2026-6734, CVE-2026-12151, CVE-2026-6733, CVE-2026-11525)
- **MODERATE**: Fixed `markdown-it` vulnerability (CVE-2026-48988)
- **MODERATE**: Fixed `js-yaml` quadratic-complexity DoS (GHSA-h67p-54hq-rp68)

### Updated
- Added `package.json` overrides pinning `form-data`, `linkify-it`, `markdown-it`, `shell-quote`, `tmp`, and `undici` to patched versions

### Verified
- All TypeScript type checks passing
- Zero security vulnerabilities detected (`npm audit`)

## [0.0.19] - 2026-07-07

### Security
- **HIGH**: Fixed `fast-uri` vulnerabilities (GHSA-q3j6-qgpj-74h6, GHSA-v39h-62p7-jpjc)
- **MODERATE**: Fixed `brace-expansion` vulnerability (GHSA-jxxr-4gwj-5jf2)
- **MODERATE**: Fixed `qs` vulnerability (GHSA-q8mj-m7cp-5q26)
- **MODERATE**: Removed vulnerable `uuid` 8.3.2 (GHSA-w5hq-g745-h8pq) by updating `@azure/msal-node` to 5.2.2+

### Verified
- Zero security vulnerabilities detected

## [0.0.18] - 2026-04-12

### Security
- **HIGH**: Fixed `flatted` vulnerability (GHSA-25h7-pfq9-p65f / GHSA-rf6f-7fwh-wjgh) — unbounded recursion DoS and Prototype Pollution via `parse()`
- **HIGH**: Fixed `lodash` vulnerability (GHSA-r5fr-rjxr-66jc / GHSA-f23m-r3pf-42rh) — Code Injection via `_.template` and Prototype Pollution via `_.unset`/`_.omit`
- **HIGH**: Fixed `picomatch` vulnerability (GHSA-3v7f-55p6-f55p / GHSA-c2c7-rcm5-vvqj) — Method Injection in POSIX character classes and ReDoS via extglob quantifiers
- **HIGH**: Fixed `undici` vulnerabilities — WebSocket 64-bit length overflow, HTTP Request/Response Smuggling, CRLF Injection, and unbounded memory DoS
- **MODERATE**: Fixed `brace-expansion` vulnerability (GHSA-f886-m6hf-6m8v) — zero-step sequence causes process hang and memory exhaustion
- **MODERATE**: Fixed `serialize-javascript` CPU exhaustion DoS via crafted array-like objects

### Updated
- `@types/vscode`: 1.109.0 → 1.115.0
- `@types/node`: 20.19.33 → 20.19.39
- `@typescript-eslint/eslint-plugin` & `parser`: 8.56.1 → 8.58.1
- `eslint`: 9.39.3 → 9.39.4
- ~40 additional transitive dependency updates

### Verified
- All TypeScript type checks passing
- All ESLint checks passing
- Zero security vulnerabilities detected

## [0.0.15] - 2026-02-27

### Security
- **CRITICAL**: Fixed minimatch vulnerability (GHSA-23c5-xmqv-rm74 - High severity)
  - Updated minimatch to version 3.1.4+ to fix ReDoS vulnerability
  - Nested *() extglobs no longer generate catastrophically backtracking regular expressions
  - All transitive dependencies updated to secure versions

### Verified
- All TypeScript type checks passing
- All ESLint checks passing
- Zero security vulnerabilities detected

## [0.0.11] - 2025-01-13

### Improved
- **DOCUMENTATION**: Enhanced README with comprehensive FAQ section
- **DOCUMENTATION**: Added troubleshooting guide for common issues
- **DOCUMENTATION**: Added security section highlighting active maintenance
- **DOCUMENTATION**: Improved screenshots section with feature highlights
- **DOCUMENTATION**: Updated release notes with version 0.0.10 security fixes

## [0.0.10] - 2025-01-13

### Security
- **CRITICAL**: Fixed tar-fs vulnerability (CVE-2025-59343 - High severity)
- **CRITICAL**: Fixed js-yaml vulnerability (CVE-2025-64718 - Moderate severity)
- **CRITICAL**: Fixed glob vulnerability (CVE-2025-64756 - High severity)
- **CRITICAL**: Fixed jws vulnerability (CVE-2025-65945 - High severity)
- **CRITICAL**: Fixed qs vulnerability (High severity)

### Improved
- Reduced extension package size from 81.58 KB to 8.08 KB
- All dependencies updated to secure versions
- Excluded unnecessary files from published package (.backup, .claude)

### Verified
- All TypeScript type checks passing
- All ESLint checks passing
- All unit tests passing
- Zero security vulnerabilities detected

## [0.0.9] - 2025-01-13

### Added
- **NEW FEATURE**: "Publish to Folder" functionality for .csproj files
- Interactive folder selection dialog for publish destinations
- Build configuration selection (Debug/Release)
- Optional target framework specification

### Improved
- Enhanced special character handling in file paths (fixes issues with !, @, #, etc.)
- Better shell command escaping for cross-platform compatibility
- Updated extension display name and description to reflect expanded functionality
- Improved user interface with clearer progress feedback

### Fixed
- Path handling issues on macOS and Linux systems
- Shell command execution with special characters in folder names

## [0.0.7] - Previous Release
- Enhanced scaffolding functionality and improved error handling

## [0.0.6] - Previous Release
- Added support for custom Database Context names
- Improved DbContext handling and selection

## [0.0.5] - Previous Release
- Minor changes to expand upon allowing the user to specify a custom input for the database context name 