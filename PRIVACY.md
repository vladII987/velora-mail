# How Velora Mail handles your data

## Accounts and providers

Velora Mail is a desktop client. It connects directly to your email provider to read, send and organize messages. The app does not route your mailbox through a Velora mail server.

Google and Microsoft sign-in uses your browser. Connecting a calendar requests separate permission to read and manage events. Calendar features may send invitations, participant details, meeting notes and responses through your provider or by email. Treat the description and attendee list of a meeting as shared information.

## Data on your computer

- Downloaded mail, message previews, search indexes, contacts, settings and calendar data are kept in a local database. This can include meeting links, locations and participant details. **Velora does not encrypt this database.**
- Passwords and long-lived sign-in tokens use the operating system’s credential store. OpenPGP private keys are kept in an encrypted vault with its key in the system credential store.
- Saved attachments and key backups remain in the locations you choose. Notifications and reminders may reveal sender names, subjects or meeting details on screen.
- Importing calendars from Thunderbird or an iCalendar file adds events to the local database.

## When information leaves your device

Mail and calendar operations exchange data with your providers and the recipients you choose. Ordinary drafts may sync to your mail server before you send a message. Turning on OpenPGP later cannot undo earlier uploads. OpenPGP does not hide the subject or recipient addresses. Calendar responses may be sent without OpenPGP even when an invitation arrived encrypted.

The reader blocks remote images by default. Choosing to show images can load them for the conversation and reveal your IP address and viewing time to the image host. Online images in signatures may also contact external servers.

## Removing an account

Removing an account clears its local mailbox records and requests removal of its saved sign-in credentials. Mail on the provider’s server remains there. Contact suggestions, search index entries, imported events, key material, exported files and backups can remain on your computer. Back up any private keys you need before deleting local data.

You can revoke access separately through [Google Account connections](https://myaccount.google.com/connections) or [Microsoft account permissions](https://account.live.com/consent/Manage). For a managed work or school account, contact your administrator.

## Support

Public GitHub issues can be read by anyone. For privacy questions, contact [vlada87ilic@hotmail.com](mailto:vlada87ilic@hotmail.com). Use fictional examples and leave out account credentials, message contents and calendar links.
