# Security Policy

## Supported versions

Only the latest release of Velora Mail gets security fixes. Please update to the newest version from
[Releases](https://github.com/vladII987/velora-mail/releases/latest) before reporting.

| Version | Supported |
|---|---|
| Latest release | ✅ |
| Older releases | ❌ |

## Reporting a vulnerability

**Please do not report security problems in public issues.**

Email **vlada87ilic@hotmail.com** with the subject `Velora Mail security`, and include:
- the Velora Mail version and your operating system;
- what the problem is and what an attacker could do with it;
- the steps to reproduce it, or a proof of concept (for example a sample message that triggers it);
- whether you would like to be credited, and under what name.

What happens next:
- We confirm receipt within **3 working days**.
- We keep you informed while we investigate. We aim to release a fix for confirmed serious issues within
  **30 days**.
- We credit you in the release notes, if you want, once the fix is out.

Please give us reasonable time to fix the problem before you disclose it publicly, and don't access, change or
delete other people's data while you research.

## Scope

In scope:
- the Velora Mail desktop app and its installer: mail rendering, attachment handling, OpenPGP, the encrypted
  storage and the master password, sign-in and calendar features, and updates;
- the documents in this repository.

Out of scope:
- vulnerabilities in third-party services, such as Gmail, Outlook.com and your mail server;
- attacks that need an already compromised computer or administrator access;
- social engineering.

## How Velora protects your data

The [Privacy Policy](PRIVACY.md) describes the protections, including encrypted local storage (SQLCipher, AES-256),
the optional master password with automatic lock, blocking of remote content, and isolated mail rendering.
