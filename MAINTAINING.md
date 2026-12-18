# Maintaining VPN

Everything needed to keep the project going: how a release is made, how the
components pinned by hand are updated, how each system is tested, and the
conventions and decisions behind the repository. User-facing documentation
is in the [README](README.md); the security policy in [SECURITY.md](SECURITY.md).

## Setting up a computer

**Windows** (where the project is maintained):

1. [Rust](https://rustup.rs) with the GNU toolchain, the same as the
   workflows: `rustup default stable-x86_64-pc-windows-gnu`, plus
   `rustup component add clippy rustfmt`.
2. MinGW-w64 from [WinLibs](https://winlibs.com) (UCRT, x86_64), extracted to
   `%USERPROFILE%\mingw64`, with `%USERPROFILE%\mingw64\bin` on the PATH — it
   provides the linker and `windres` (the icon and version resource).
3. [GitHub CLI](https://cli.github.com), signed in as the repository owner
   (`gh auth login`), and Git with the commit identity of the repository:
   the owner's GitHub `noreply` e-mail, never a personal address.

Check it with `cd rust; cargo test` and `.\build-release.ps1`.

**Linux** (to test): any recent Ubuntu, in a virtual machine or WSL, with
`sudo apt install build-essential pkg-config libgtk-3-dev openvpn`. macOS
has no local setup: it is built and tested on GitHub (see below).

## Conventions

- **English only in the repository**: code (identifiers included in new or
  changed code), comments, commit messages, README, SECURITY, this file and
  the release notes. The app itself is bilingual: every text the user sees
  goes through `tr!("português", "English")` / `trf!` (`rust/src/i18n.rs`).
- Older code still has Portuguese identifiers; renaming them is a separate,
  deliberate task. When renaming, keep whatever is stored or crosses
  versions: the JSON keys of `contas.dat` (`#[serde(rename)]`), command-line
  arguments such as `--apos-atualizar`, file names such as `contas.dat` and
  `VPN.exe.antigo`, the `VPNLNX1` header and installed paths.
- **Commits**: English, one line saying what changed and why, authored by
  the repository owner. No `Co-Authored-By` or other attribution trailers.
  Stage files by name (never `git add -A`).
- **Never commit `.ovpn` files** (they hold private keys; `.gitignore` blocks
  them) or any real account, password, seed or token.
- Before pushing: `cargo fmt`, `cargo clippy --all-targets -- -D warnings`
  and `cargo test` (the `check` workflow repeats them on the three systems).
- GitHub's language bar shows only Rust: helper scripts are marked
  `linguist-detectable=false` in `.gitattributes`; add new script types there.
- Everything that depends on the operating system lives in
  `rust/src/platform/<system>/`, with the same modules and functions on every
  system (see the README's structure section). Shared code never uses
  `#[cfg(target_os)]`.

## Making a release

Versions follow `MAJOR.MINOR.PATCH`. Users are only offered a release once it
is published as **Latest** (the app reads `releases/latest`, which ignores
drafts and pre-releases).

1. Make sure `main` is green (the `check` workflow) and up to date locally.
2. Bump the version in three places, in one commit named `Version X.Y.Z`:
   - `rust/Cargo.toml` — `version = "X.Y.Z"`
   - `rust/app.rc` — `FILEVERSION X,Y,Z,0`, `PRODUCTVERSION X,Y,Z,0`,
     `"FileVersion"` and `"ProductVersion"`
   - `rust/Cargo.lock` — run `cargo update --offline -p vpn` in `rust/`
3. Optional local check on Windows: `.\build-release.ps1` in `rust/`.
4. Push `main`, then the tag:

   ```bash
   git tag vX.Y.Z
   ```

   ```bash
   git push origin main vX.Y.Z
   ```

5. The [`release` workflow](.github/workflows/release.yml) builds on clean
   GitHub machines — Windows (`VPN.exe`), Linux on Ubuntu 22.04 so the
   binary runs on glibc 2.35 and newer (`VPN-linux-x86_64`) and macOS with a
   real connection test (`VPN-macos.zip`) — attaches a build provenance
   attestation to each file and creates a **draft** release with them,
   `LICENSE` and `THIRD-PARTY-LICENSES.txt`. It refuses a tag that does not
   match `Cargo.toml`. Follow it with `gh run watch`.
6. Check the draft's files: download them (`gh release download vX.Y.Z`),
   then `gh attestation verify <file> --repo Antxj/vpn` for each one, and
   confirm the version (Windows: file properties; macOS:
   `CFBundleShortVersionString` in `VPN.app/Contents/Info.plist`).
7. Replace the generated notes with release notes (format below) and
   publish: `gh release edit vX.Y.Z --notes-file notes.md --draft=false --latest`.

To test the builds without releasing, run the workflow by hand on any
branch: `gh workflow run release.yml --ref <branch>` (no tag, no release; the
files and the macOS test screenshots are left as run artifacts).

### Release notes

English only, short and professional: what users gain, not how it was built
or tested. A bold title line, a few bullet points (`- **Area** — what
changed`), then, always, these closing lines:

```markdown
Users of earlier versions are notified of this version inside the app.

**Authenticity:** every file is built by GitHub directly from this repository's source code and has a published SHA-256 and a build provenance attestation — check it with `gh attestation verify <file> --repo Antxj/vpn`. On Windows, SmartScreen may ask for confirmation on the first run: **More info** › **Run anyway**.

---
[Verifying the download](https://github.com/Antxj/vpn#verifying-the-download) · [Privacy](https://github.com/Antxj/vpn#privacy) · GPL-3.0-or-later
```

When a release requires users to authorize the app again on Linux or macOS
(a new helper version, see below), say so in one line.

## Keeping dependencies current

- **Rust crates and GitHub Actions**: [Dependabot](.github/dependabot.yml)
  opens pull requests once a month (minor and patch crate updates grouped in
  one). The `check` workflow runs on each; merge when green. Major versions
  (e.g. `windows-sys`, `sha2`, `argon2`, `embed-resource`) can change APIs:
  check them locally first, and for `argon2` make sure existing backups
  still import (the backup tests cover this).
- **Components pinned by hand**, which Dependabot cannot see: the Windows
  OpenVPN installer (MSI) and, for macOS, OpenVPN, OpenSSL, LZO and LZ4. The
  [`upstream` workflow](.github/workflows/upstream.yml) compares them with
  upstream on the 1st of every month and opens (or updates) the issue
  "Upstream updates: OpenVPN / OpenSSL / LZO / LZ4".

### Updating the embedded OpenVPN

1. **Windows MSI**: find the new `OpenVPN-<version>-I<build>-amd64.msi` on
   <https://build.openvpn.net/downloads/releases/>. Download it, check its
   Authenticode signature (OpenVPN Inc.) and compute its SHA-256
   (`Get-FileHash`). Update `$msiVersao` and `$msiSha256` in
   `rust/build-release.ps1` and `MSI_VERSION` in `rust/build.rs`.
2. **macOS**: update `OPENVPN_VERSAO` / `OPENVPN_SHA256` (and OpenSSL, LZO,
   LZ4 the same way, OpenSSL staying in its LTS series) in
   `rust/build-release-macos.sh`. Take the SHA-256 from the official source
   tarball after verifying its GPG signature.
3. Update the versions in `THIRD-PARTY-LICENSES.txt`.
4. Run `.\build-release.ps1` locally (it verifies the MSI's hash and
   signature), commit, and release as usual. Windows users with an older
   OpenVPN then see the **Update** notice; macOS users get the new OpenVPN
   with the app (macOS asks once for an administrator to install it).

The Windows update runs the MSI with `/i <msi> /qn /norestart` and **no
`ADDLOCAL`**, so Windows Installer keeps the features already installed (an
OpenVPN GUI installed by the user stays; the app's minimal install does not
gain one). A first install uses
`ADDLOCAL=OpenVPN,OpenVPN.Service,Drivers,Drivers.TAPWindows6`.

## Testing

- `cargo test` on each system (the `check` workflow does it on every push and
  pull request). Tests use a temporary folder and an in-memory key: they
  never touch the everyday app's accounts or keyring.
- **Windows**: the maintainer's PC is a real environment — do not stop the
  installed OpenVPN service or upgrade its OpenVPN while testing. Use
  `VPN_INSTANCE=test` and a separate `APPDATA` for a second app instance.
  For installer tests, use a temporary branch with a workflow on a GitHub
  Windows runner instead of the local machine.
- **Linux**: a VM or WSL with a desktop (in WSL, an X server such as Xvfb
  with `GDK_BACKEND=x11` keeps the windows off the real desktop). WSL has no
  logind session, so the strict polkit rule refuses `pkexec` there: relax it
  for the test and run the authorization again to restore it. For DNS tests,
  run a single distribution at a time (WSL distributions share the network,
  including the `127.0.0.53` resolver), with the test OpenVPN server in a
  network namespace.
- **macOS**: no Mac is needed. The `release` workflow's macOS job runs
  `rust/test-macos-connection.sh` on a GitHub Mac: the one-time
  authorization, a real connection to a local test server with a TOTP
  check, a dangerous `.ovpn` refused, nothing left behind after `kill -9`,
  start hidden and second instance; screenshots go to the
  `macos-connection-test` artifact.
- **Screenshots** for the README (`docs/en/`): `VPN_SCREENSHOT` opens the app
  directly on a screen, `VPN_LANGUAGE=en`, sample accounts in a separate
  `APPDATA` (see the variables table in the README).

## How the pieces fit (things that are easy to forget)

- **Windows** never runs as administrator: connections go through the OpenVPN
  interactive service (`\\.\pipe\openvpn\service`), like OpenVPN GUI. UAC is
  only asked to install or update OpenVPN, to add a non-administrator user
  to `OpenVPN Administrators`, or to run `tapctl.exe` for an extra adapter.
- **Linux** connects through a root helper: the app copies itself to
  `/usr/local/libexec/vpn-openvpn-helper` at the one-time polkit
  authorization (group `vpn-openvpn`, local and active sessions only) and
  runs it with `pkexec ... --openvpn-helper`. The helper accepts only the
  app's own options, refuses `.ovpn` directives that would run programs, and
  stops OpenVPN when the app's end of its stdin closes. It also applies the
  DNS the server pushes (`--up/--down "<helper> --vpn-dns up|down"`, per
  tunnel interface, through `resolvectl` or `resolvconf`).
- **macOS** ships its own OpenVPN (built by `build-release-macos.sh`, never
  Homebrew, which is user-writable) and installs it root-owned with the
  helper under `/Library/PrivilegedHelperTools/io.github.antxj.vpn.*`, run
  through a per-user `sudoers.d` rule.
- **Whenever the Linux or macOS helper changes**, increase
  `VERSAO_DO_AJUDANTE` in `rust/src/platform/linux/service.rs` (or
  `macos/service.rs`): users are asked to authorize once more, which
  installs the new helper. Mention it in the release notes.
- Accounts: `contas.dat` (Windows: DPAPI; Linux/macOS: AES with a key in the
  keyring/Keychain, or in a file when there is none).

## Decisions

- **License**: GPL-3.0-or-later. The official OpenVPN MSI is redistributed
  unmodified (see `THIRD-PARTY-LICENSES.txt`).
- **No code signing for now**: SignPath Foundation declined the application
  (not enough reputation yet); Certum Open Source is the paid alternative.
  The updater already requires the same publisher once the running
  executable is signed — choose one certificate and keep it. Until then,
  authenticity comes from the SHA-256 and the build provenance attestation.
- **Linux and macOS are labelled experimental**, both tested on real
  machines. Linux ships a single binary (no `.deb`); macOS a `.zip` with an
  unsigned universal `VPN.app` (no Apple developer fee).
- **Nothing opens by itself**: update checks are discreet (a link in the
  window, a tray item, one notification); the update window only opens on
  click.
- **The OpenVPN GUI is never installed** by the app: it would add a second
  VPN icon to the tray.
- **Documentation is English only**; the app stays bilingual.
