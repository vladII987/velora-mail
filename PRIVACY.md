# Velora Mail Privacy Policy

Effective 23 December 2026 · Applies to Velora Mail 1.0.0 and later

Velora Mail ("Velora", "the app") is a desktop email and calendar client made by Vladimir Ilic ("we"). This policy
explains what data the app handles, where it goes, and how it's protected.

**In short:**
- Velora runs on your computer and has no servers of its own.
- Your mail, calendar and sign-ins never come to us.
- They are stored encrypted on your device, and they leave it only to go to the mail, calendar and drive providers
  you choose.

## 1. Data the app handles

| Data | Why | Where it's kept |
|---|---|---|
| Email messages, folders and attachments list | To show, search and organize your mail | Your device, encrypted database |
| Drafts and messages waiting to be sent, with copies of their attachments | So nothing you write is lost, and so it can be sent later | Your device, encrypted database |
| A backup file, only when you create one: accounts, sign-ins, encryption keys, rules, contacts, settings, drafts | To move Velora to another computer | Where you save it, encrypted with your own password |
| Search index of your mail | Fast search | Your device, encrypted database |
| Contacts (addresses you wrote to or received from) | Address suggestions | Your device, encrypted database |
| Calendar events (title, time, place, meeting link, organizer, attendees, notes) | Calendar, agenda and reminders | Your device, encrypted database |
| Account settings, signatures and rules | So the app works the way you set it up | Your device, encrypted database |
| Mail passwords and Google/Microsoft sign-in tokens | To connect to your accounts | Your device, encrypted database |
| Google Drive and OneDrive file lists and storage usage, if you connect a drive | To browse and manage your files | Memory only, while the app is open |
| OpenPGP keys | Encrypted and signed mail | Your device, encrypted key store |

Attachments and drive files are downloaded when you preview, attach or save them. The app holds them in memory and
writes them to disk only where you choose to save them. *Open externally* saves such a copy and opens it in your
default app; for an encrypted message that copy is decrypted.

## 2. Where data goes

Velora connects only to:

- **Your mail providers' servers (IMAP and SMTP)**, to fetch and send mail.
- **Google**, when you use *Sign in with Google* or connect a Google calendar.
  - Sign-in goes through Google's own page in your browser.
  - Scopes requested: `https://mail.google.com/` (mail), `https://www.googleapis.com/auth/calendar.events`
    (calendar, only after you choose *Connect calendar*), `https://www.googleapis.com/auth/drive` (Google Drive,
    starting with version 1.2.6 and only after you choose *Connect to Google Drive*), and `openid email profile`.
- **Microsoft**, when you use *Sign in with Microsoft* or connect a Microsoft calendar or OneDrive.
  - Scopes requested: `IMAP.AccessAsUser.All`, `SMTP.Send` (mail), `Calendars.ReadWrite` on Microsoft Graph
    (calendar, only after you choose *Connect calendar*), `Files.ReadWrite` on Microsoft Graph (OneDrive, starting
    with version 1.2.6 and only after you choose *Connect to OneDrive*), and `offline_access openid email profile`.
- **Your connected drives.** These permissions allow reading and changing your files, but the app does so only when
  you act: open a folder, preview, download, upload, attach, rename, move, copy, share or move to trash. *Share with
  anyone* creates a link that anyone can open, and asks you first. *Save to drive* uploads the attachment you chose;
  if the message was encrypted, the uploaded copy is decrypted.
- **The recipients you send mail to**, and meeting attendees when you answer or send invitations.
- **Remote images in messages**, only when you choose *Show images* for that message.
- **GitHub**, starting with version 1.1.1, to check the latest public Velora Mail release at startup, every
  24 hours while running, and when you choose *Check for updates*. GitHub receives your IP address and a
  request identifying Velora Mail, not your installed version, mail or account details. The version comparison
  happens on your device. You can turn off automatic checks in *Settings → General → Software updates*.
  Updates are downloaded from GitHub only when you request them: by Velora itself when you choose *Update now*
  (Windows installer and AppImage, from version 1.2.7), otherwise in your browser.
  The Microsoft Store edition is updated by the Store and does not make this check.

Velora does **not** send your mail or account details to us or to GitHub. It doesn't collect analytics,
telemetry or crash reports, show advertising or sell data.

## 3. Google user data

Velora's use and transfer of information received from Google APIs follows the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements. In particular:

- Google user data (mail, calendar events and Google Drive files) is used only to provide the email, calendar and
  drive features you see in the app, on your device.
- It is not transferred to anyone except as needed to provide those features at your request (for example,
  sending a mail or a meeting reply). It is not used for advertising.
- No human reads it. It is not used to train AI or machine learning models.

## 4. Storage and security

- **Encryption:** everything the app stores is in a SQLCipher database encrypted with AES-256.
  - By default, the database key is kept in your operating system's protected keychain (Windows Credential
    Manager, macOS Keychain or Linux Secret Service).
  - With the optional **master password**, the key is locked with your password (Argon2id) and isn't stored in the
    keychain. The app then locks after inactivity and when the computer sleeps.
- **Connections:** all connections to providers use TLS. Certificates are verified.
- **Mail display:** messages are shown in an isolated, script-free view, and remote content is blocked by default.
- **Document previews:** rendered on your device. Documents are not sent to a conversion service, and macros don't run.
- **Calendar import:** importing from Thunderbird reads a temporary copy of Thunderbird's calendar file on your
  device. Nothing is changed in Thunderbird.

## 5. Your choices and control

- **Remove an account** (Settings → the account → Remove) to delete its mail and sign-in from the app.
- **Disconnect a calendar** (Settings → Calendar) to stop calendar access and delete its events from the app.
- **Disconnect a drive** (in the drive panel) to delete its sign-in from the app. Your files on the drive stay.
- **Revoke access** at any time:
  - Google: [myaccount.google.com/permissions](https://myaccount.google.com/permissions);
  - Microsoft: [account.live.com/consent/Manage](https://account.live.com/consent/Manage), or your organization's
    portal.
- **Delete everything:** uninstall Velora, then delete the folder `%APPDATA%\app.veloramail.desktop` on Windows
  or `~/.local/share/app.veloramail.desktop` on Linux.
  With a master password, *Start over* on the unlock screen deletes all local data.
- **Forgotten master password:** there is no recovery. That is how the encryption protects you.

## 6. Children

Velora is a general-purpose email client and isn't directed at children under 13 (or the minimum age in your
country).

## 7. Changes

We will publish changes to this policy in this repository with a new effective date. Significant changes will be
mentioned in the release notes.

## 8. Contact

Questions about privacy: **vlada87ilic@hotmail.com**.
