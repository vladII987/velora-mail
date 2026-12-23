<div align="center">
  <img src="velora.png" width="88" height="88" alt="">
  <h1>Velora Mail</h1>
  <p>A fast, private desktop email client with a meeting calendar, for Gmail, Outlook and IMAP accounts.</p>
  <p><strong>Free for personal and business use</strong></p>
  <p><a href="https://github.com/vladII987/velora-mail/releases/latest">Download</a> · <a href="PRIVACY.md">Privacy</a> · <a href="SECURITY.md">Security</a> · <a href="SUPPORT.md">Support</a> · <a href="LICENSE">License</a></p>
</div>

Your mail stays on your computer, encrypted, and Velora runs no servers of its own. The application is closed
source: this repository holds its downloads and documentation, and GitHub's automatic "Source code" archives
contain only these documents.

## Download

Get the latest installer from **[Releases](https://github.com/vladII987/velora-mail/releases/latest)**:

| Platform | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Velora.Mail_<version>_x64-setup.exe` |
| Ubuntu 24.04+, Debian 13+, Linux Mint 22+ | `Velora.Mail_<version>_amd64.deb` |
| Fedora 40+, openSUSE Tumbleweed, RHEL/Alma 10 | `Velora.Mail-<version>-1.x86_64.rpm` |
| Any other 64-bit Linux (glibc 2.39+) | `Velora.Mail_<version>_amd64.AppImage` |
| Standalone Flatpak (GNOME 51 runtime) | `Velora-Mail-<version>-x86_64.flatpak` |

On Windows, run the installer and follow the steps.

On Linux:
- `.deb`: run `sudo apt install ./Velora*.deb`.
- `.rpm`: run `sudo dnf install ./Velora*.rpm` (on openSUSE, `sudo zypper install ./Velora*.rpm`).
- AppImage: make the file executable (`chmod +x Velora*.AppImage`) and run it.
- Flatpak: run `flatpak install --user --bundle --reinstall ./Velora-Mail-*.flatpak` with one bundle in the folder.

Velora needs a keyring service such as GNOME Keyring or KWallet. Without one, it asks for a master password.

See **[INSTALL-LINUX.md](INSTALL-LINUX.md)** for terminal commands.

Starting with 1.1.1, Velora checks for updates at startup and every 24 hours while running. Choose **View update**
or **Later** in the sidebar. **Settings → General → Software updates** lets you check manually or turn off
automatic checks. Downloads and installation start only when you choose.

- **Windows installer and AppImage**, from 1.2.7 on: choose **Update now**. Velora downloads the new version, checks its
  signature, saves the message you are writing, installs the update and starts again.
- **DEB, RPM and Flatpak**: download the new package, quit Velora and install it over the old version.
- **Microsoft Store**: the Store updates Velora.

> **"Windows protected your PC".** The installer is not code-signed yet, so Windows SmartScreen may warn about an
> unknown publisher. Choose **More info → Run anyway**. Download it only from this page.

## Features

- **Mail.** Any IMAP/SMTP account, plus **Sign in with Google** and **Sign in with Microsoft**
  (Gmail, Outlook.com, Hotmail, Microsoft 365).
  - All inboxes in one list, conversations, fast full-text search, folders and subfolders, rules and signatures.
  - Rich text editing, drafts, Undo Send and scheduled send. Without a connection, messages wait and leave later.
  - **Unread only** with one click, and the keyboard: ↑/↓ move between conversations, **Delete** moves to Trash
    and opens the next one, **Ctrl+A** selects all, **F5** checks for new mail.
- **Privacy first.** Remote images are blocked until you allow them. Mail is shown in an isolated, script-free
  view, and links open in your browser.
- **OpenPGP.** Read and send encrypted, signed mail that works with Thunderbird and other OpenPGP apps, with key
  management built in.
- **Meeting calendar.**
  - Each account has its own calendar: Google Calendar, the Outlook/Microsoft 365 calendar, or meeting
    invitations from mail. Accept, Tentative or Decline from the message.
  - Create **meetings** (with a Google Meet or Teams link) and **events**, and import calendars from
    Thunderbird or `.ics` files.
- **Reminders** above the clock, with Join, Dismiss and Snooze, Outlook-style. Velora keeps running in the tray.
- **Google Drive and OneDrive.** Connect the drive that belongs to your Google or Microsoft account.
  - Browse, upload, download, rename, move, copy, share and trash files and folders next to your mail.
  - Right-click a file and choose **Add as attachment**, or save a received attachment to a drive.
- **Document preview.** Open PDF, Word (`.docx`), Excel (`.xls`, `.xlsx`), LibreOffice Calc (`.ods`), CSV, text and
  image files from mail or a drive. Previews are read-only and rendered on your computer.
- **Encrypted storage.**
  - Everything Velora stores is encrypted with AES-256 (SQLCipher): mail, the search index, contacts, the
    calendar and sign-ins.
  - An optional **master password** locks it all, with an automatic lock.

## Getting started

1. Start Velora Mail and choose **Add account**.
2. For Gmail or Outlook/Hotmail, use **Sign in with Google** or **Sign in with Microsoft**. For other providers,
   enter your address and password (or app password) and Velora fills in the server settings it knows.
3. Optional:
   - **Settings → Calendar → Connect calendar** for Google or Microsoft calendars.
   - **Connect to Google Drive** or **Connect to OneDrive** under **All inboxes**.
   - **Settings → Privacy & Security** for a master password.

Help with common questions (SmartScreen, the Google "unverified app" screen, enabling IMAP in Outlook) is in
[SUPPORT.md](SUPPORT.md).

## Privacy and security

- Update checks contact GitHub without sending your mail, account details or installed version.
- There is no Velora server, no telemetry and no advertising.
- Mail, sign-ins and settings are stored on your computer in an encrypted database.

The details are in the [Privacy Policy](PRIVACY.md). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

Velora Mail is **free for personal and commercial use** under the [Velora Mail License](LICENSE). It is not
open source: modifying it, reverse engineering it or redistributing it is not allowed.

Commercial licenses, white-label versions and acquisition of the software are available by agreement: contact
**vlada87ilic@hotmail.com**.

Velora Mail includes open-source components; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Changes

See [CHANGELOG.md](CHANGELOG.md).

---

© 2026 Vladimir Ilic. All rights reserved.
