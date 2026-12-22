# Installing Velora Mail on Linux (command line)

Velora Mail runs on 64-bit Linux with **glibc 2.39 or newer**, which means 2024-or-newer distributions such as
Ubuntu 24.04, Debian 13, Linux Mint 22, Fedora 40, openSUSE Tumbleweed and RHEL/Alma 10. Check yours with:

```bash
ldd --version | head -1      # needs 2.39 or higher
uname -m                     # needs x86_64
```

Pick the section for your distribution. Each one downloads the package, checks it and installs it.

## 0. Choose the version

Use the newest release automatically:

```bash
VERSION=$(curl -s https://api.github.com/repos/vladII987/velora-mail/releases/latest | grep -oP '"tag_name": "v\K[^"]+')
BASE="https://github.com/vladII987/velora-mail/releases/download/v$VERSION"
echo "Velora Mail $VERSION"
```

Or pick a version yourself: `VERSION=1.2.6` and then the same `BASE=` line.

Run the commands of one section below in the same terminal, so `VERSION` and `BASE` are still set.

## 1. Ubuntu, Debian, Linux Mint, Pop!_OS (.deb)

```bash
cd /tmp
curl -LO "$BASE/Velora.Mail_${VERSION}_amd64.deb"
sha256sum "Velora.Mail_${VERSION}_amd64.deb"     # compare with the checksum file
sudo apt update
sudo apt install "./Velora.Mail_${VERSION}_amd64.deb"
```

## 2. Fedora, RHEL, AlmaLinux, Rocky (.rpm)

```bash
cd /tmp
curl -LO "$BASE/Velora.Mail-${VERSION}-1.x86_64.rpm"
sha256sum "Velora.Mail-${VERSION}-1.x86_64.rpm"   # compare with the checksum file
sudo dnf install "./Velora.Mail-${VERSION}-1.x86_64.rpm"
```

## 3. openSUSE Tumbleweed (.rpm)

```bash
cd /tmp
curl -LO "$BASE/Velora.Mail-${VERSION}-1.x86_64.rpm"
sha256sum "Velora.Mail-${VERSION}-1.x86_64.rpm"   # compare with the checksum file
sudo zypper --no-gpg-checks install "./Velora.Mail-${VERSION}-1.x86_64.rpm"
```

The package isn't signed with a GPG key yet, so `--no-gpg-checks` is needed; check the SHA-256 above instead. If
zypper reports a missing WebKit dependency, use the AppImage (section 4).

## 4. Any other distribution: AppImage (Arch, Manjaro, NixOS, …)

```bash
mkdir -p ~/Applications && cd ~/Applications
curl -LO "$BASE/Velora.Mail_${VERSION}_amd64.AppImage"
sha256sum "Velora.Mail_${VERSION}_amd64.AppImage"  # compare with the checksum file
chmod +x "Velora.Mail_${VERSION}_amd64.AppImage"
./"Velora.Mail_${VERSION}_amd64.AppImage"
```

AppImages need FUSE 2. If the AppImage doesn't start, install it:

```bash
sudo apt install libfuse2t64      # Ubuntu 24.04+ / Debian 13
sudo dnf install fuse-libs        # Fedora
sudo pacman -S fuse2              # Arch / Manjaro
```

## 5. Standalone Flatpak (x86-64)

This is a direct download, not a Flathub listing. You need Flatpak and access to the GNOME 51 runtime.

```bash
curl -fLO "$BASE/Velora-Mail-${VERSION}-x86_64.flatpak"
curl -fLO "$BASE/SHA256SUMS-${VERSION}.txt"
sha256sum --ignore-missing -c "SHA256SUMS-${VERSION}.txt"
```

Check that the Flatpak shows `OK`, then install as your desktop user:

```bash
flatpak install --user --bundle --reinstall "./Velora-Mail-${VERSION}-x86_64.flatpak"
```

## Start Velora

- From the applications menu: **Velora Mail**.
- From a terminal: `mailapp` (for the .deb or .rpm), or `~/Applications/Velora.Mail_*.AppImage`.

## Keyring (needed once)

Velora keeps its database key in the system keyring. GNOME, KDE, Cinnamon and most desktops already have one.
On a minimal system, install one and log in again:

```bash
sudo apt install gnome-keyring    # Ubuntu / Debian / Mint
sudo dnf install gnome-keyring    # Fedora
sudo zypper install gnome-keyring # openSUSE
```

Without a keyring, Velora asks you to set a master password instead.

## Update

Choose **Settings → General → Software updates** or repeat section 0 and the instructions for your package.
Quit Velora before installing.

The AppImage updates itself from 1.2.7 on: choose **Update now** there. The file is replaced in place and keeps its name,
so it must be in a folder you can write to.

## Uninstall

```bash
sudo apt remove velora-mail       # .deb
sudo dnf remove velora-mail       # .rpm on Fedora / RHEL / Alma
sudo zypper remove velora-mail    # .rpm on openSUSE
rm ~/Applications/Velora.Mail_*.AppImage   # AppImage
```

The commands above keep your data. To also delete all local Velora data (mail, accounts, settings and OpenPGP keys
stored in Velora), run:

```bash
rm -rf ~/.local/share/app.veloramail.desktop ~/.config/app.veloramail.desktop
```

## Checksums

Starting with 1.1.1, download `SHA256SUMS-<version>.txt` alongside the package. For earlier versions, see the release notes:
[github.com/vladII987/velora-mail/releases](https://github.com/vladII987/velora-mail/releases).

## Problems

See [SUPPORT.md](SUPPORT.md) or [open an issue](https://github.com/vladII987/velora-mail/issues/new/choose).
