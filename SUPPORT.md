# Support

## Getting help

- **Questions and problems:** open an [issue](https://github.com/vladII987/velora-mail/issues/new/choose) and
  choose *Bug report* or *Feature request*. Please never include passwords or private mail in an issue.
- **Security problems:** don't open an issue; follow [SECURITY.md](SECURITY.md).
- **Licensing, commercial use and partnerships:** vlada87ilic@hotmail.com.

## Common questions

### Windows says "Windows protected your PC" when I run the installer
The installer isn't code-signed yet, so SmartScreen doesn't recognize the publisher. If you downloaded it from
this repository's [Releases](https://github.com/vladII987/velora-mail/releases), choose **More info → Run anyway**.

### Google says "Google hasn't verified this app"
Velora's Google sign-in is waiting for Google's verification. Choose **Advanced → Go to Velora Mail (unsafe)** to
continue. You can see and revoke Velora's access at any time at
[myaccount.google.com/permissions](https://myaccount.google.com/permissions).

### My Outlook.com / Hotmail account doesn't connect
Turn on IMAP in Outlook on the web: **Settings → Mail → Forwarding and IMAP → Let devices and apps use IMAP**.
Then use *Sign in with Microsoft*, because Outlook.com no longer accepts passwords for IMAP.

### My work Microsoft 365 account asks for administrator approval
Your organization controls which apps may access mail and calendars. Ask your IT administrator to approve
Velora Mail.

### Another provider rejects my password
Many providers (Yahoo, iCloud, and Gmail without *Sign in with Google*) need an **app password** when two-step
verification is on. Create one in your provider's security settings and use it instead of your normal password.

### Why can't I preview a document?
Previews are limited to 25 MiB, or 16 MiB for spreadsheets, and password-protected files aren't supported. The older
`.doc` format and LibreOffice Writer (`.odt`) have no preview yet. Download the file and open it in its own app.

### My Google calendar says "Google Calendar API has not been used in project …"
This message is for whoever builds Velora; users of the official release shouldn't see it. If you do, please
[open an issue](https://github.com/vladII987/velora-mail/issues).

### I forgot my master password
There is no way to recover it, because the data is encrypted with it. On the unlock screen, choose **Start over**
to delete the local data and set Velora up again. Your mail on the servers is not affected, but OpenPGP keys
stored only in Velora are lost unless you backed them up.

### Velora keeps running after I close the window
That's so reminders and new-mail notifications keep coming. Quit it from the icon next to the clock (**Quit**), or
turn this off in **Settings → General → Keep running in the background**.

### Where does Velora store its data?
On Windows, in `%APPDATA%\app.veloramail.desktop`; on Linux, in `~/.local/share/app.veloramail.desktop`. Everything
there is encrypted.

### Linux: how do I install it from the terminal?
See [INSTALL-LINUX.md](INSTALL-LINUX.md) for commands for Ubuntu/Debian, Fedora/RHEL, openSUSE and the AppImage.

### Linux: Velora asks for a master password at the first start
Velora keeps its database key in the system keyring (GNOME Keyring, KWallet or another Secret Service). If none is
running, it asks for a master password instead. Install and unlock a keyring to open Velora without one.

### Linux: "GLIBC_2.39 not found"
The packages need a 2024-or-newer distribution (glibc 2.39+), such as Ubuntu 24.04, Debian 13, Fedora 40 or
openSUSE Tumbleweed.
