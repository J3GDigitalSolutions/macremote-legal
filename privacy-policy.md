# MacRemote Privacy Policy

**Last updated:** 19 August 2026  
**App:** MacRemote (`com.j3gdigital.macremote`)  
**Publisher:** J3G Digital

This policy describes how MacRemote handles information on your Mac.

## Summary

MacRemote is a local Remote Desktop client. It does **not** operate an account server, analytics backend, or advertising network. Connection lists, credentials, and session logs stay on your Mac unless you export them or send a session over RDP to a host you choose.

## Information stored on your Mac

| Data | Where | Purpose |
| --- | --- | --- |
| Saved connections (name, host, port, username, display settings) | SQLite in `~/Library/Application Support/MacRemote/` | Your connection library |
| Passwords | macOS Keychain | Sign in to remote computers you configure |
| Trial start date | macOS Keychain | Enforce the local trial |
| Diagnostic logs | `~/Library/Logs/MacRemote/` | Troubleshooting on this Mac |

We do not upload that data to J3G Digital.

## Remote Desktop sessions

When you connect, MacRemote (via FreeRDP) sends keyboard, pointer, clipboard, audio, and optional folder redirection to **the host you typed** (for example a Windows PC or an RDP-enabled Linux server on your network). That traffic never goes through J3G Digital. You are responsible for using hosts you are authorized to access.

## Purchases

Subscriptions are processed by **Apple** through StoreKit / the App Store. Apple’s privacy policy applies to payment, Apple ID, and receipt data. J3G Digital does not receive your full card number.

## What we do not do

- No third-party analytics or crash reporters in the app
- No advertising identifiers
- No tracking across other companies’ apps
- No sale of personal data

## Children

MacRemote is intended for professional use. It is not directed at children under 13.

## Your choices

- Delete a saved connection in the app
- Remove Keychain items for MacRemote in **Keychain Access**
- Uninstall the app and delete `~/Library/Application Support/MacRemote` and `~/Library/Logs/MacRemote`

## Changes

We may update this policy when the app’s data handling changes. The date at the top will change.

## Contact

J3G Digital  
Email: j3gdigitalsolution@gmail.com
