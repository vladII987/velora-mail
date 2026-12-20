# Changelog

All notable changes to Velora Mail are listed here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and Velora Mail uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

[1.0.0]: https://github.com/vladII987/velora-mail/releases/tag/v1.0.0
