# Changelog

All notable changes to Velora Mail are listed here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and Velora Mail uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] - 2026-12-25

### Added
- Today's meetings are in the message list, among the messages, with a line at the present moment. A click opens the day
  in the calendar.
- A star on every message in the list.

### Changed
- A new look in the light and the dark theme: the message list is a time line with the time of each message at its side.
- The newest unread message of the day has a large title and its first words. The other messages show the sender and the
  subject.
- In the calendar, days with meetings are green and today is orange.
- A new app icon: a blue V on a light ground.

## [1.5.2] - 2026-12-24

1.5.1 was not published; its changes are here.

### Added
- *Copy link* next to *Join* on a meeting in the calendar.
- If a Microsoft account can't make Teams meetings, the meeting form offers your connected Google account for a Meet link.
  Velora also tells you when Google or Microsoft made no link.

### Changed
- New mail is announced as soon as the server reports it. Before, Velora went through Inbox, Sent and Drafts first, which
  took minutes in a large mailbox.
- A new meeting needs a connected Google or Microsoft calendar, which makes the video link and sends the invitations.
  Without one, or with another kind of account, you can still create events.

### Fixed
- A message that arrived while Velora was checking the mailbox could go unnoticed until the next check.
- A short loss of network no longer shows an error, and the message about a longer one goes away once mail can be checked.
- Changing a meeting made before its calendar was connected no longer makes a second copy of it.

## [1.5.0] - 2026-12-23

### Added
- *Send later*, the arrow next to Send: tomorrow morning, Monday morning, or a date and time you pick, up to a year ahead.
  Scheduled messages wait in *Unsent*, where you can send them now, edit them, change the time or delete them.
- *Start Velora Mail when I sign in*, in *Settings → General → Background*. It is off until you turn it on, and starts
  Velora next to the clock. The Flatpak doesn't have it.

### Changed
- Restoring a backup asks you to send or delete the messages waiting in Unsent first.

### Fixed
- The packages named the MIT license by mistake. Velora Mail is, as before, under the Velora Mail License.

## [1.4.0] - 2026-12-23

### Added
- *Create backup* in *Settings → General*: one file with your accounts, sign-ins, OpenPGP keys, rules, contacts,
  settings, calendar items kept in Velora and drafts with their attachments, encrypted with a password you choose.
  Mail is not in it: it is downloaded from the server again.
- *Restore*, in Settings and on the first screen of a new Velora. It shows what the file holds before anything changes,
  and moves the data that was there to a separate folder. A wrong password or a damaged file changes nothing.
- With a master password, Velora asks for it before creating or restoring a backup.

## [1.3.0] - 2026-12-23

### Added
- *Undo* after Send: a message waits 10 seconds, and Undo brings it back with its text, attachments and recipients.
- *Unsent*: without a connection, or while the server isn't responding, a message waits and leaves by itself later, also
  after a restart. If the server refuses it, Velora says why and lets you edit it. If the connection breaks at the very
  end, Velora asks you instead of sending it twice.
- What you write is kept in the encrypted database on your computer within a second. After a crash it waits in Unsent.
- Drafts of encrypted messages. They stay on your computer; turning encryption on also removes a readable version saved
  in Drafts before.

### Changed
- Attachments are sent as they were when you attached them, also if the file was changed or deleted since.
- Quitting right after Send lets the message go first, for up to 15 seconds.
- Removing an account says how many unsent messages are deleted with it.
- Updated the libraries that clean message HTML and show PDF files.

### Fixed
- A draft reopened on the same computer has its attachments and the quoted message again.

## [1.2.7] - 2026-12-22

### Added
- *Update now* in *Settings → General → Software updates*, for the Windows installer and the AppImage: Velora downloads
  the new version, checks its signature, installs it and starts again. Later versions can be installed this way;
  1.2.7 itself is installed by hand once.
- Before it restarts, Velora saves the message you are writing to Drafts, or asks you if it can't.

### Unchanged
- DEB, RPM and Flatpak packages are still downloaded in the browser. The Microsoft Store updates its own edition.

## [1.2.6] - 2026-12-22

### Added
- Google Drive and OneDrive next to your mail: browse, upload (also by drag and drop), download files and whole
  folders, create folders, rename, move, copy, share and move to trash. Each drive is connected separately and only
  when you choose.
- *Add as attachment* on any drive file, and *Save to drive* on received attachments.
- Read-only previews of PDF, DOCX, XLS, XLSX, ODS, CSV, text and image files from mail and drives, rendered on your
  computer. PDF previews include search, zoom and printing.
- *Open externally* saves a copy of an attachment and opens it in your default app.

## [1.1.1] - 2026-12-22

### Added
- Sidebar notifications for new releases. Check manually or disable automatic checks in
  *Settings → General → Software updates*. Nothing downloads or installs automatically.
- A standalone Flatpak for x86-64 Linux using the GNOME 51 runtime.

### Fixed
- Velora starts on Linux without the AppIndicator tray library. Without a tray, minimize the window
  to keep notifications and reminders running; closing it quits the app.
- Launching Velora again brings the existing window forward.

## [1.1.0] - 2026-12-21

### Added
- Click *N unread* above the message list to show only unread conversations; click again to show all. It finds
  every unread conversation in the folder, not only the ones already loaded.
- The Up and Down arrow keys open the conversation above or below.
- The Delete key moves the selected conversations, or the open one, to Trash and opens the next one.

## [1.0.2] - 2026-12-20

### Fixed
- Drafts are identified by their Message-ID instead of a reusable local number: a draft deleted elsewhere while its
  editor is open no longer takes the new version with it, and Discard in an old editor can't hit another draft.
- A save that reached the server but couldn't be finished here no longer leaves a duplicate draft.
- Discard always reaches the server, also for a draft saved moments ago or while offline; a failed Discard is shown
  and keeps the editor open.
- Renaming a folder renames its subfolders too.
- The one-time cleanup of sign-ins left by removed accounts runs again with exact rules.

## [1.0.1] - 2026-12-20

### Fixed
- Velora no longer freezes when removing an account, connecting or disconnecting a calendar, or switching an
  account to a password.
- Removing an account also removes its sign-ins and search entries, all or nothing.
- Start-up never creates a new key over existing encrypted data. A keychain that doesn't answer or a busy data file
  offers *Try again*; *Start over* keeps the old files in a backup folder, readable with their key.
- The master password is turned on or off only after checking that the key opens your data.
- Conversations show their newest message, with flags from all of their messages.
- Actions on several conversations no longer mark mail as read or touch other folders.
- Drafts are no longer lost on Close or after a failed send, no longer duplicated, and replacing or discarding one
  never affects another message.
- A move that can't be queued for the server isn't applied locally either.
- A late token renewal can't bring back a removed account's sign-in; a failed password change leaves the account as
  it was.

### Changed
- A one-time cleanup at the first start removes sign-ins of removed accounts and search entries of deleted messages.

## [1.0.0] - 2026-12-20

First public release.

### Mail
- Any IMAP/SMTP account, and *Sign in with Google* and *Sign in with Microsoft* (Gmail, Outlook.com, Hotmail,
  Microsoft 365).
- All inboxes in one list, conversations, fast full-text search, folders and subfolders, rules, signatures with
  pictures, a rich text editor, and drafts.
- Address suggestions that ignore spam and senders posing as you.
- OpenPGP: encrypted and signed mail, compatible with Thunderbird, with key management.

### Calendar
- Each account has its own calendar: Google Calendar, the Outlook/Microsoft 365 calendar (*Connect calendar*), or
  invitations by mail.
- A mini month above *New message*, and a full calendar with an agenda and Join links (Teams, Meet, Zoom, Webex).
- An invitation bar in messages with Accept / Tentative / Decline.
- **Create meeting** (with a Google Meet or Teams link) and **Create event**, with editing and deleting.
- Import from Thunderbird or `.ics` files.
- Outlook-style reminders above the clock, with Join, Dismiss and Snooze. Velora keeps running in the tray.

### Privacy and security
- Encrypted storage (SQLCipher, AES-256) for mail, search, contacts, the calendar and sign-ins.
- An optional master password, with an automatic lock after inactivity and sleep.
- Remote images blocked by default, isolated script-free mail rendering, and no telemetry.

## Before 1.0.0
Internal test builds 0.1.0–0.1.19 (December 2026). Installing 1.0.0 over any of them keeps your data.

[1.2.6]: https://github.com/vladII987/velora-mail/releases/tag/v1.2.6
[1.1.1]: https://github.com/vladII987/velora-mail/releases/tag/v1.1.1
[1.0.0]: https://github.com/vladII987/velora-mail/releases/tag/v1.0.0
