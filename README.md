<p align="center">
  <img src="docs/logo.png" width="112" alt="VPN icon">
</p>

<h1 align="center">VPN</h1>

<p align="center">
  <a href="https://github.com/Antxj/vpn/releases/latest"><img src="https://img.shields.io/github/v/release/Antxj/vpn?label=Download&style=for-the-badge&color=2563eb" alt="Download the latest version"></a>
</p>

App for Windows, [Linux](#linux) and [macOS](#macos) that connects to one or
**several OpenVPN VPNs at the same time**, generating the Google Authenticator token automatically — no need to
open the phone app for every connection. If a connection drops, it
reconnects by itself with a fresh token.

Written in **Rust**: a single native file per system, with no installer. On
Windows, the ~12 MB `VPN.exe` already ships the official OpenVPN installer;
on macOS, OpenVPN comes inside the app; on Linux, the app uses the
distribution's OpenVPN.

The interface is available in English and Brazilian Portuguese, following
the system language (it can be set under **Settings** ⚙ › Language).

| Dark theme | Light theme |
|---|---|
| ![Dark theme](docs/en/home_dark.png) | ![Light theme](docs/en/home_light.png) |

| Accounts | Edit account | Settings |
|---|---|---|
| ![Account list](docs/en/accounts.png) | ![Account editor](docs/en/editor.png) | ![Settings](docs/en/settings.png) |

If OpenVPN Community is not installed, the app shows a notice and installs it
silently from the embedded official installer (the check runs every 5
seconds — as soon as OpenVPN is found, the notice goes away):

![OpenVPN missing notice](docs/en/openvpn_missing.png)

## How it works

Each account has a name, an `.ovpn` file, a username and an authentication
method. When an account's toggle is switched on, the app starts a dedicated
OpenVPN process for it with the management interface enabled (`--management` +
`--management-query-passwords`) and answers every username/password prompt
with the account's password. When the account uses a token, it is generated
(TOTP, RFC 6238) **on every** authentication prompt — so the initial
connection, periodic renegotiations and reconnections after a drop all work
without user intervention.

- **Multiple accounts**: each with its own toggle on the home screen, status,
  IP and traffic; several can be connected at the same time
- **Log per account**: with two or more accounts in the log, discreet tabs
  show everything together ("All", each account name in its own color) or one
  account at a time. **Copy** puts the open tab on the clipboard, ready to
  send to whoever gives support — passwords, seeds, usernames and the
  computer name are hidden; one account's tab also brings the end of
  OpenVPN's own log
- **Drop notifications**: when a connection that was up stays down for 15
  seconds, a system notification says so, and another one when it is back
  (can be turned off under **Settings** ⚙ › Notifications; respects "do not
  disturb")
- **Four authentication methods** per account: token (Google
  Authenticator), fixed password, password + token (the password followed by
  the 6-digit code), or certificate only — picked automatically when the
  `.ovpn` file has no `auth-user-pass`, so no username is needed
- **Accounts screen**: add, edit and remove; the editor shows the
  current token so it can be compared with the phone before saving
- **System tray**: closing or minimizing does not disconnect. The icon
  summarizes all accounts (green: connected and none in transition; amber:
  some connecting or reconnecting; gray: none connected), the tooltip lists
  each connection, and the right-click menu toggles each account, plus
  "Disconnect all" and "Exit"
- **No administrator rights**: the app runs as a regular user and asks
  OpenVPN's interactive service to start each connection — the same approach
  as OpenVPN GUI. Windows only asks for administrator permission for occasional
  tasks: installing OpenVPN, authorizing a non-administrator Windows account
  once, or creating an extra network adapter (details in
  [Administrator rights](#administrator-rights))
- **Simultaneous connections**: each one needs its own virtual network
  adapter; OpenVPN 2.7 creates another one when all are in use, and the app
  falls back to OpenVPN's own `tapctl.exe` otherwise. If the fast adapter
  (DCO) is held by another OpenVPN — such as the OpenVPN Windows service —
  the app reconnects with the normal adapter by itself
- **Server not responding**: after 30 seconds without an answer from the
  server, the card shows "the server is not responding" and the log explains
  it; the app keeps trying and the notice goes away when the server answers
- **Full tunnel and split tunnel together**: each card shows whether the VPN
  carries **all traffic** (full tunnel) or **only the VPN's network** (split
  tunnel) — the app learns this on the first connection, from the routes the
  server created. One of each can be on at the same time, in any order: the
  full-tunnel VPN keeps the other VPNs' servers outside it, so they do not
  drop when it connects (details in [Routes](#routes))
- **Conflicting routes warning**: if two accounts send all traffic through
  the VPN, the app warns before connecting the second one — only the last one
  would work as the default route
- **English or Portuguese**: follows the system language; either one can be
  set under **Settings** ⚙ › Language
- **Connect on open**: the small "on open" box under each account's switch
  makes it connect by itself whenever the app opens
- **Settings** (⚙ button): start with Windows, start minimized in the tray,
  theme, language and update checks — all in one place, with the same
  switches as the home screen, and a discreet link to this source code
- **QR code import**: the same QR code used to enroll Google Authenticator
  fills in the username and seed (image file or pasted screenshot)
- **Single instance**: opening the exe again just restores the existing
  window
- **Embedded OpenVPN installer**: users without OpenVPN solve it with one
  click — the app runs the official OpenVPN Inc. MSI (redistributed
  unmodified, see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt)) in silent
  mode, installing only the core, the service and the TAP-Windows6 driver —
  deliberately **without** the OpenVPN GUI, which would add a second VPN icon
  to the tray
- **OpenVPN version check**: on Windows, when the installed OpenVPN is older
  than the one inside the app, a notice offers **Update**, which upgrades it with the
  same official installer while keeping the components already installed
  (the OpenVPN connections of the computer drop for about a minute, so the
  app asks first). On Linux, OpenVPN older than 2.6 gets a notice with
  [how to update it](#updating-openvpn-on-linux)
- Accounts (username, seed and password) are stored encrypted with **DPAPI**
  (bound to the Windows account that saved them)
- **Account backup**: **Settings** ⚙ › Account backup exports every account,
  with its `.ovpn` files, to one file protected by a password of your choice
  (Argon2id + AES-256-GCM), to take them to another computer or Windows
  account; importing it puts the `.ovpn` files back where they were or, on
  another computer, under `%APPDATA%\VPN\configs`
- **Light**: the window is drawn with OpenGL (about 40 MB in Task Manager
  with the window open). In remote desktop sessions, virtual machines and PCs
  without a video driver, where OpenGL cannot open the window, the app uses
  DirectX 12 by itself. A few seconds after going to the tray, it gives the
  window's memory back to Windows (a few MB)
- The original `.ovpn` files are used without any modification
- **Unobtrusive updates**: every 6 hours the app checks this repository's
  [Releases](../../releases); when there is a new version, a link appears at
  the top of the window, an item in the tray menu and a system notification
  (clicking it opens the update). "Update now"
  downloads, verifies and replaces the executable, reopens the
  app and reconnects the VPNs that were on (details in [Updates](#updates))

## Requirements

Windows is described here; Linux and macOS have sections of their own
([Linux](#linux), [macOS](#macos)).

- **Windows 10 or 11** (64-bit)
- The `.ovpn` configuration file of each VPN
- For token accounts: the seed (the base32 key from the Google Authenticator
  enrollment — or the QR code itself)

OpenVPN Community does **not** need to be installed: the app installs it if
missing (and uses the existing installation when there is one).

The app does **not** run as administrator. Windows only asks for that
permission when OpenVPN needs to be installed, and in the other occasional
cases described in [Administrator rights](#administrator-rights).

## For users

1. Download `VPN.exe` from the [Releases](../../releases) page
2. Open it
3. If the yellow notice appears, click **Install now**, accept the Windows
   administrator prompt and wait ~1 minute
4. Under **Accounts** › **New account**, pick the `.ovpn` file, enter the
   username and authentication (or use **Import QR code…**) and save
5. On the home screen, switch the account's toggle on

On the first run, Windows SmartScreen may warn about an "unrecognized app":
click **More info** › **Run anyway**.

## Linux

![VPN on Linux](docs/en/linux.png)

**Requirements**

- An x86_64 desktop with GTK 3 — Ubuntu 22.04+, Debian 12+, Fedora 36+,
  Linux Mint, Pop!_OS and others
- OpenVPN from your distribution: `sudo apt install openvpn`
  (Fedora: `sudo dnf install openvpn`). Version 2.6 or later is recommended:
  Ubuntu 22.04 and Linux Mint 21 still ship 2.5, which works but is no longer
  maintained — see [Updating OpenVPN on Linux](#updating-openvpn-on-linux)
- For the tray icon: a tray area — built in on Ubuntu, KDE, Xfce, Cinnamon
  and MATE; on GNOME, the *AppIndicator* extension — and the AppIndicator
  library (`libayatana-appindicator3-1`, or `libappindicator-gtk3` on
  Fedora), present on most desktops. Without it the app still works, with no
  tray icon: closing the window only minimizes it

**Install**

1. Download `VPN-linux-x86_64` from [Releases](../../releases)
2. Make it executable and open it: `chmod +x VPN-linux-x86_64 && ./VPN-linux-x86_64`
3. Add your accounts

**Security** — on the first connection, an administrator authorizes your
account once (polkit). From then on, connections start without a password
through a dedicated helper that only runs OpenVPN: it accepts only the app's
own options, refuses configurations that would run programs with
administrator rights, and stops OpenVPN as soon as the app closes. Saved
accounts are encrypted with a key kept in your desktop keyring.

**Internal names** — the DNS servers and domains the VPN sends are applied
automatically (through systemd-resolved, or resolvconf), so internal names
resolve to their internal addresses while connected, exactly as on Windows.
They are set only on that VPN's own network interface and removed when it
disconnects, so several connections never overwrite each other's DNS and
names of the local network keep working. Each connection's log shows a
"VPN DNS applied" line with what was set.

Everything else works as on Windows: several connections at once, automatic
token, tray icon, notifications, start with the system, backup and updates.

### Updating OpenVPN on Linux

Ubuntu 22.04, Linux Mint 21 and other older releases ship OpenVPN 2.5, no
longer maintained by the OpenVPN project; VPN shows a notice when it finds
it. On Ubuntu, Linux Mint and Debian, install the current version from the
OpenVPN project's official repository:

```bash
sudo mkdir -p /etc/apt/keyrings && wget -qO- https://swupdate.openvpn.net/repos/repo-public.gpg | sudo gpg --dearmor --yes -o /etc/apt/keyrings/openvpn-repo-public.gpg
```

```bash
echo "deb [signed-by=/etc/apt/keyrings/openvpn-repo-public.gpg] https://build.openvpn.net/debian/openvpn/release/2.6 $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") main" | sudo tee /etc/apt/sources.list.d/openvpn.list
```

```bash
sudo apt update && sudo apt install openvpn
```

Fedora and other distributions already ship a current OpenVPN: just keep
the system up to date.

**Uninstall**: turn off **Start with the system** (**Settings** ⚙) or
delete `~/.config/autostart/vpn.desktop`, exit the app from the tray, delete
the downloaded file and `~/.config/vpn`, then remove the authorization:

```bash
sudo rm -f /usr/local/libexec/vpn-openvpn-helper /usr/share/polkit-1/actions/io.github.antxj.vpn.policy /etc/polkit-1/rules.d/49-vpn-openvpn.rules /etc/polkit-1/localauthority/50-local.d/49-vpn-openvpn.pkla
```

```bash
sudo gpasswd -d "$USER" vpn-openvpn
```

## macOS

**Requirements**

- macOS 11 (Big Sur) or later, on Apple Silicon or Intel
- Nothing else — OpenVPN is included

**Install**

1. Download `VPN-macos.zip` from [Releases](../../releases) and open it
2. Drag **VPN.app** to **Applications** and open it from there
3. The first time, macOS asks you to confirm an app downloaded from the
   internet: **System Settings › Privacy & Security › Open Anyway**
4. Add your accounts

**Security** — OpenVPN comes inside the app, built from the official source
code with every component verified. On the first connection, an
administrator authorizes your user once; from then on, connections start
without a password through a dedicated helper installed in the system's
protected area, with the same safeguards as on Linux. Saved accounts are
encrypted with a key kept in the Keychain (after an update, macOS may ask
once to allow it: choose **Always Allow**).

Everything else works as on Windows: several connections at once, automatic
token, menu bar icon, notifications, start with the system, backup and
updates.

**Uninstall**: quit the app from the menu bar icon, delete **VPN.app** and
`~/Library/Application Support/VPN`, then remove the authorization:

```bash
sudo rm -f /Library/PrivilegedHelperTools/io.github.antxj.vpn.helper /Library/PrivilegedHelperTools/io.github.antxj.vpn.openvpn /Library/PrivilegedHelperTools/io.github.antxj.vpn.dns-updown /etc/sudoers.d/vpn-openvpn ~/Library/LaunchAgents/io.github.antxj.vpn.plist
```

## For developers

How releases are made, how the pinned components (OpenVPN, OpenSSL…) are
updated and the project's conventions are in [MAINTAINING.md](MAINTAINING.md).

Requirements: [Rust](https://rustup.rs) (toolchain
`stable-x86_64-pc-windows-gnu`, the same as the release workflow) and
MinGW-w64 ([WinLibs](https://winlibs.com)) on the PATH — or the MSVC
toolchain with Visual Studio Build Tools.

```powershell
cd rust
cargo test               # TOTP, accounts, state, adapters, QR, MSI, updates, routes, language, DNS
cargo test -- --ignored servico_real   # starts a real openvpn.exe through the OpenVPN service
.\build-release.ps1      # downloads and verifies the MSI, tests and builds the release (~12 MB)
```

Before a pull request: `cargo fmt` and `cargo clippy --all-targets -- -D warnings`.
The [check workflow](.github/workflows/check.yml) runs them, and the tests,
on Windows, Linux and macOS for every pull request (Dependabot's included).
Tests never touch the everyday app's files or keyring: they use a
temporary folder of their own.

`build-release.ps1` is the **only** correct way to build a release: it
downloads the official OpenVPN installer (`rust/assets/openvpn.msi`, not in
the repository), verifies its SHA-256 and OpenVPN Inc. signature, removes
local paths from the binary and validates the result. A plain
`cargo build --release` produces an executable **without** the embedded
installer and with machine paths.

Linux: Rust, `pkg-config` and the GTK 3 development files
(`sudo apt install build-essential pkg-config libgtk-3-dev`), then
`bash rust/build-release-linux.sh` (tests, build without machine paths, checks).

macOS: Xcode Command Line Tools and Rust with the `aarch64-apple-darwin` and
`x86_64-apple-darwin` targets, then `bash rust/build-release-macos.sh`: it
builds OpenVPN with OpenSSL, LZO and LZ4 from their official sources (pinned
SHA-256) for both processors, runs the tests and assembles the universal
`VPN.app` and `VPN-macos.zip`. On GitHub, `rust/test-macos-connection.sh` then
makes a real connection with that build to a local test server.

Structure: the code shared by every system is in `rust/src/`; everything
that talks to the operating system is in
[`rust/src/platform/`](rust/src/platform/mod.rs), with one folder per system
(`windows/`, `linux/`, `macos/`) holding the **same modules with the same
interface** — the rest of the app does not know which system it runs on.
Code used by more than one system sits next to them (`unix/` for Linux and
macOS, `rfd_dialogs.rs` for Windows and macOS), re-exported by each folder.

```
rust/src/
  main.rs        startup and the state shared by the whole app
  tray.rs        tray icon and its menu
  ui/            the window (egui): mod.rs (app state, each frame), one file
                 per screen (home, accounts_screen, editor, settings_screen,
                 backup_window, update_window), theme.rs, widgets.rs
  engine.rs      accounts and active connections
  vpn.rs         one connection: OpenVPN, management interface, drops
  state.rs       per-account state and log
  accounts.rs    account model, authentication, validation
  settings.rs    saved settings and accounts (contas.dat)
  backup.rs      password-protected account backup
  update.rs      checking for and installing new versions
  routes.rs      full/split tunnel, routes that keep other VPNs outside
  dialogs.rs     native dialogs (messages, questions, files)
  i18n.rs        Portuguese/English and the tr!/trf! text macros
  support.rs     "Copy" of the log, without secrets
  totp.rs        TOTP (RFC 6238)    qr.rs  QR code import
  platform/
    mod.rs       the interface every system implements
    windows/     Win32: DPAPI, OpenVPN interactive service, UAC, registry,
                 WinHTTP/WinVerifyTrust, DirectX 12 fallback, embedded MSI
    linux/       GTK tray and dialogs, pkexec/polkit authorization,
                 /proc/net/route, XDG autostart
    macos/       menu bar icon, Keychain, sudo authorization with the app's
                 own OpenVPN, sysctl routes, LaunchAgent, .zip updates
    unix/        Linux + macOS: the root helper (.ovpn checks), accounts key,
                 single instance, window, downloads (ureq)
    rfd_dialogs.rs  Windows + macOS: native dialogs
```

Modules in each `platform/<system>/`: `desktop` (window, tray icon,
notifications), `dialogs`, `installer`, `locale` (system language and local
time), `openvpn` (where OpenVPN and the configs are), `paths` (data folder),
`renderer`, `routing` (routing table), `secret` (protection of the accounts),
`service` (starting OpenVPN without administrator rights), `single` (single
instance), `startup` (start with the system) and `updater` (download and
checks of a new version); Windows also has `elevate` (UAC).

Useful variables for development and testing:

| Variable | Effect |
|---|---|
| `VPN_OPENVPN` | points to an alternative `openvpn.exe` (non-existent = forces the notice) |
| `VPN_INSTANCE` | separates a test instance from the everyday app |
| `VPN_SKIP_HINT` | does not show the first-time tray notification |
| `VPN_SCREENSHOT` | documentation screenshots: with `accounts`, `edit`, `new`, `settings`, `settings-end`, `update`, `export` or `import:<file>`, opens directly on that screen |
| `VPN_LANGUAGE` | forces `pt` or `en` (screenshots) |
| `VPN_RENDERER` | forces `opengl` or `dx12` to draw the window |
| `VPN_SEM_CHAVEIRO` | Linux and macOS: keeps the accounts key in a file instead of the keyring/Keychain (tests and CI) |
| `VPN_UPDATE_URL` | queries another address instead of the GitHub API (update tests) |
| `VPN_TEST_IP`, `VPN_TEST_FULL` | `cargo test -- --ignored vpn_real`: classifies a VPN that is really connected (adapter IP, `yes`/`no` for full tunnel) |
| `VPN_EXEMPLO_JSON` | `cargo test -- --ignored grava_contas_de_exemplo`: saves the sample accounts of a JSON file, encrypted, for screenshots |
| `APPDATA` | redirect to a test folder so the real accounts are not touched (Linux: `XDG_CONFIG_HOME`) |

## Updates

There is no dedicated server: the app queries
`api.github.com/repos/Antxj/vpn/releases/latest` 30 seconds after opening and
then every 6 hours. That endpoint ignores pre-releases, so a version only reaches
users when it is published as final. The request sends no user data (GitHub
only sees the IP address and the app version in the User-Agent) and can be
turned off under **Settings** ⚙ › "Check for new versions".

Nothing opens by itself: when there is a new version, only the blue
"Version X available" link appears at the top of the window (plus an item in
the tray menu). The window below only opens when the user clicks it:

![Update available](docs/en/update.png)

When the user clicks **Update now**:

1. the release's file for that system (`VPN.exe`, `VPN-linux-x86_64` or
   `VPN-macos.zip`) is downloaded and only accepted if it has exactly the
   SHA-256 that GitHub publishes for the asset;
2. if the running executable is digitally signed, the new one must have a
   valid signature **from the same publisher** — from the first signed
   version on, no unsigned version is ever installed;
3. the current executable is renamed with the `.antigo` suffix (deleted on
   the next start) and the new one takes its place (on macOS, inside
   `VPN.app`, which is then signed again ad hoc);
4. the app disconnects the VPNs and closes; the new version opens by itself
   and reconnects the accounts that were connected.

## Administrator rights

Changing the network (routes, the virtual adapter address, DNS) requires
administrator rights in Windows. Instead of running as administrator, the app
asks the **OpenVPN interactive service** (`OpenVPNServiceInteractive`,
installed with OpenVPN) to start `openvpn.exe`; the service performs those
changes itself and undoes them when the connection ends. This is how OpenVPN
GUI works too.

Windows asks for administrator permission (UAC) only in these cases:

| When | Why |
|---|---|
| Installing OpenVPN (once) | the official installer changes the system |
| First connection of a Windows account that is **not** an administrator (once) | the service only lets members of the Administrators group or of the `OpenVPN Administrators` group start configs from any folder; the app offers to add the account to that group |
| All network adapters in use and OpenVPN cannot create another one (rare) | the app runs OpenVPN's `tapctl.exe` to create it |

## Routes

There are two kinds of VPN:

- **full tunnel**: all internet traffic goes through the VPN — the server
  sends `redirect-gateway` and OpenVPN creates the `0.0.0.0/1` and
  `128.0.0.0/1` routes through the VPN;
- **split tunnel**: only the company networks go through the VPN; everything
  else uses the regular internet connection.

One of each at the same time works, because Windows always uses the most
specific route. There is one catch: when the full-tunnel VPN connects, the
split-tunnel VPN's traffic **to its own server** would start going through
the other VPN, and it would drop. So a full-tunnel VPN is started with one
extra route per server of the other connected VPNs, through the local network
gateway (`--route <ip> 255.255.255.255 net_gateway`). OpenVPN itself adds
these routes (through its interactive service — the app has no administrator
rights), follows network changes on reconnect (e.g. a laptop moving to
another Wi-Fi) and removes them when it disconnects. A split-tunnel VPN
connected *after* the full-tunnel one simply goes through it. Servers with
internal addresses (10.x, 172.16–31.x, 192.168.x, 100.64–127.x) are not
excluded: they are only reachable through the local network itself or through
another VPN.

Each VPN's type is learned when it connects: the app checks whether its
adapter received the default route (or both halves `0.0.0.0/1` +
`128.0.0.0/1`). This also covers the common case where `redirect-gateway`
comes from the server rather than from the file. The result is saved in the
account, shown on the card and used by the two-full-tunnels warning. Changing
the account's `.ovpn` file clears the saved type.

Known limitation: with both connected, internal names of the split-tunnel VPN
(such as `intranet.company.local`) may stop resolving if the full-tunnel VPN
takes over DNS. If that happens, please open an issue.

## Security

- Seeds and passwords are **never** stored in plain text: only encrypted in
  `contas.dat` — on Windows with DPAPI in `%APPDATA%\VPN`; on Linux in
  `~/.config/vpn` and on macOS in `~/Library/Application Support/VPN`, with
  a key kept in the desktop keyring or the Keychain
- No password/token is written to a file — the password is sent to OpenVPN
  through the management interface, which listens only on `127.0.0.1`
- Each OpenVPN connection log is kept in the `logs` folder next to
  `contas.dat` (useful for support); at the usual log levels (`verb` up to 4) OpenVPN does not log
  passwords or tokens
- User interface startup failures are logged in
  `%APPDATA%\VPN\startup-error.log`; the log only contains technical details
  of the graphics initialization
- `.ovpn` files are in `.gitignore` (they contain private keys) — **never**
  commit them to this repository

## Privacy

The app does not collect or send user data. Its only network connections are:

- the **VPNs configured by the user** (servers defined in each account's
  `.ovpn` file);
- the **check for new versions** on GitHub (described in
  [Updates](#updates)), which sends no user data — GitHub only sees the IP
  address and the app version — and can be turned off under **Settings** ⚙ ›
  "Check for new versions". The
  [GitHub privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
  applies.

Accounts, passwords and seeds stay on the computer only, encrypted (see
[Security](#security)).

## Uninstalling

On Windows (Linux and macOS: see their sections above). The app has no
installer. If **Start with Windows** is on, turn it off first
(**Settings** ⚙), so Windows does not keep an entry pointing to a deleted
file. Then exit the app (tray › **Exit**) and delete `VPN.exe`. To
also remove the saved accounts and logs, delete the `%APPDATA%\VPN` folder.
If OpenVPN Community was installed by the app, it can be removed under
**Windows Settings › Apps › Installed apps › OpenVPN**.

## Verifying the download

`VPN.exe` is not digitally signed yet (that is why SmartScreen may warn on
the first run). Every release is built
exclusively by the [release workflow](.github/workflows/release.yml) on
GitHub Actions, from the source code in this repository, and is reviewed
before being published.

To check that your copy is the published one, compare its SHA-256 with the one
shown next to `VPN.exe` on the [Releases](../../releases) page:

```powershell
Get-FileHash .\VPN.exe -Algorithm SHA256
```

The built-in updater does this check by itself before replacing the
executable.

Since version 1.2.0, each `VPN.exe` also carries a
[build provenance attestation](../../attestations): a proof, signed by
GitHub, of the workflow and the commit it was built from. With the
[GitHub CLI](https://cli.github.com):

```powershell
gh attestation verify .\VPN.exe --repo Antxj/vpn
```

On Linux, the same with the Linux file:

```bash
sha256sum VPN-linux-x86_64
```

```bash
gh attestation verify VPN-linux-x86_64 --repo Antxj/vpn
```

On macOS, with the `.zip`:

```bash
shasum -a 256 VPN-macos.zip
```

```bash
gh attestation verify VPN-macos.zip --repo Antxj/vpn
```

## License

[GPL-3.0-or-later](LICENSE). Third-party components (the official OpenVPN
installer, Rust libraries and fonts) and their licenses are listed in
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
