# Security policy

## Supported versions

Only the latest release published on the
[Releases](https://github.com/Antxj/vpn/releases) page receives fixes. The app
checks for new versions by itself and can update with one click.

## Reporting a vulnerability

Please **do not** open a public issue for security problems. Report them
privately through GitHub instead: open the repository's **Security** tab and
click **Report a vulnerability**.

Include what you found, how to reproduce it, your system and the app version
(shown under **Settings** ⚙ › Updates). You will get an answer
as soon as possible, and the fix will be credited to you in the release notes
if you wish.

## Scope

Of particular interest:

- exposure of saved accounts, passwords or TOTP seeds (stored with Windows
  DPAPI in `%APPDATA%\VPN\contas.dat`; on Linux in
  `~/.config/vpn/contas.dat` and on macOS in
  `~/Library/Application Support/VPN/contas.dat`, encrypted with a key kept
  in the desktop keyring or the Keychain);
- the account backup file (`.vpnbackup`: Argon2id + AES-256-GCM) and the
  import of its `.ovpn` files;
- the update mechanism (download, SHA-256 and signature checks, executable
  replacement);
- the OpenVPN management interface, which listens only on `127.0.0.1`;
- the use of the OpenVPN interactive service (options passed to it), the
  elevated helper that authorizes a Windows account (`--authorize-openvpn-user`)
  and the elevated run of the embedded OpenVPN installer (install and update);
- on Linux, the root helper run through pkexec
  (`/usr/local/libexec/vpn-openvpn-helper --openvpn-helper`): the options and
  `.ovpn` directives it accepts, the polkit rule installed by the one-time
  authorization, and how it applies the DNS settings pushed by the server
  (`--vpn-dns`, run by OpenVPN as root);
- on macOS, the root helper run through sudo
  (`/Library/PrivilegedHelperTools/io.github.antxj.vpn.helper --openvpn-helper`),
  the sudo rule and the root-owned OpenVPN installed by the one-time
  authorization, and the OpenVPN build itself (`rust/build-release-macos.sh`).

Vulnerabilities in OpenVPN itself should be reported to the
[OpenVPN project](https://community.openvpn.net/openvpn/wiki/SecurityAnnouncements).
