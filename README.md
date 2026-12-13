![Relay 1.0: your phone and PC, working as one](https://github.com/Amrit-droid-og/relay-releases/releases/download/v1.0.0/Relay-1.0-poster.png)

[Watch the 25-second ad](https://github.com/Amrit-droid-og/relay-releases/releases/download/v1.0.0/Relay-1.0-ad.mp4)

# Relay downloads

Signed release binaries for Relay, a phone ↔ PC companion (Android + Linux + Windows). Get the newest files from **[Releases](../../releases/latest)**:

* `relay-<version>.apk`: Android app
* `Relay-<version>-linux-x86_64.tar.gz`: Linux PC
* `Relay-<version>-windows-x86_64.zip`: Windows PC

The other files (`manifest.txt`, bare binaries) are for automatic updates.


Relay connects your Android phone to your PC over your local network:
touchpad and keyboard, clipboard sync, files both ways, notifications, media
and volume control, find-my-phone, links, remote commands, call alerts, and
(on Linux) any PC window streamed to the phone with touch control. Everything
is end-to-end encrypted and works without an account or internet connection.

## 1. PC

**Linux** (x86_64; tested on KDE Plasma 6 / Wayland; window streaming needs
GStreamer with VA-API, NVENC or QSV):

```
tar xzf Relay-*-linux-x86_64.tar.gz
cd relay-linux
./install-linux.sh          # installs to ~/.local/bin, starts with your desktop session
```

The script asks for sudo once to open the Relay ports to your LAN (ufw or
firewalld) and, if needed, to allow keyboard/mouse injection via /dev/uinput.
Remove with `./uninstall-linux.sh` (`--purge` also deletes pairings).

**Windows 10/11** (x86_64):

1. Unzip `Relay-*-windows-x86_64.zip`.
2. Right-click `install-windows.ps1` → **Run with PowerShell** (approve the
   administrator prompt: it only adds firewall rules for private networks).
3. Make sure your Wi-Fi is set to a **Private** network.

Relay starts at every logon. Remove with `uninstall-windows.ps1`.

## 2. Phone

Install `relay-*.apk` (allow "install unknown apps" for your browser or file
manager when Android asks). Android 10 or newer, 64-bit ARM.

## 3. Pair

On the PC open a terminal and run `relay pair`, then tap **Scan QR code** in
the app. Confirm the same id on both screens. From then on the phone
reconnects by itself, also in the background (Relay shows a small
notification while it is connected).

## Useful PC commands

```
relay status            # connected phone, battery, link quality
relay send <file>       # file to the phone (saved in Downloads/Relay)
relay share <link>      # link or text to the phone
relay ring              # make the phone ring at full volume
relay peers | revoke <id> | update | version
```

Commands the phone may run on the PC are listed in `commands.txt` in Relay's
data folder (`~/.local/share/relay` on Linux, `%LOCALAPPDATA%\Relay` on
Windows): one `Name = command` per line.

## Updates

Every install updates itself from signed releases; there is nothing to
download again by hand.
