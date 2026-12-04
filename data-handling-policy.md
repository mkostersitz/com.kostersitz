---
layout: default
title: Data Handling Policy
---

# Data Handling Policy

**Last updated:** December 4, 2026

This page describes, in practical terms, what data **Mike Kostersitz** handles for **Clockwork Ascent**, **NullRoute**, **CloudAmp**, and **Duo-Notes**, where it goes, and how it is managed. For user-facing privacy information, see the [Privacy Policy]({{ '/privacy-policy/' | relative_url }}).

## Data inventory

### All Apps

| Data | Source | Purpose | Required or optional |
|------|--------|---------|---------------------|
| Crash logs and stack traces | Platform crash reporting (Apple / Microsoft) | Bug investigation and fixes | Optional — opt out varies by platform (see Privacy Policy) |
| Store install/usage metrics (aggregated, anonymous) | App Store Connect / Microsoft Store | Understand usage trends | Not configurable — handled by platform |
| Support email content and email address | User-submitted | Resolve support issues | Optional — only when user contacts support |

### CloudAmp (additional)

| Data | Source | Purpose | Required or optional |
|------|--------|---------|---------------------|
| Microsoft sign-in token | User sign-in via Microsoft (MSAL) | Authenticate to OneDrive; keep you signed in | Required — cached on device, DPAPI-encrypted |
| File/folder list from your chosen OneDrive music folders | Microsoft Graph (OneDrive) | Browse and stream your library | Required for playback |
| Library index and playlists | User actions in app | Restore your library; roam across devices | Stored locally and in a private OneDrive app folder (`/Apps/CloudAmp`); clearable in app |

### Clockwork Ascent (additional)

| Data | Source | Purpose | Required or optional |
|------|--------|---------|---------------------|
| Game progress and settings | User gameplay | Save and restore progress | Stored locally on the device only; not synced via iCloud; may be included in the user's own device backups |
| Record of owned products | Apple (StoreKit) | Unlock purchased chapters offline | Stored locally on the device; purchases themselves are processed by Apple |

### Duo-Notes (additional)

| Data | Source | Purpose | Required or optional |
|------|--------|---------|---------------------|
| Notebooks, pages, handwriting, sticky notes and inserted items | User actions in app | Keep and show your journal | Stored on the device only, in the app's container and an App Group container shared only with its own widget and intents extensions; not synced, no iCloud; may be included in the user's own device backups |
| Photos you insert | Photo library or camera, only when you insert a photo | Place the chosen photo on a page | Optional — only the chosen photo is copied into the journal |

Duo-Notes contains no network code and sends no data to us or anyone else.

### NullRoute (additional)

| Data | Source | Purpose | Required or optional |
|------|--------|---------|---------------------|
| Game save data and settings | User gameplay | Save and restore progress | Stored locally; optionally in user's iCloud account (Apple platforms only); local only on Windows |

## Storage and access

- **Crash data:** Stored and processed by the platform (Apple on iOS/macOS, Microsoft on Windows). We access aggregate reports through the respective developer dashboards. No raw personal identifiers are available to us.
- **Support communications:** Received via email. Access is limited to Mike Kostersitz. Stored in email infrastructure subject to that provider's security practices.
- **App data (saves, settings, playlists):** Stored on the user's device. On Apple platforms, optionally synced to the user's personal iCloud account. On Windows, stored locally; CloudAmp additionally backs up its library index and playlists to a private app folder in the user's own OneDrive (`/Apps/CloudAmp`). Mike Kostersitz does not have access to this data.
- **CloudAmp sign-in token:** The Microsoft sign-in token is cached on the device, encrypted at rest with Windows DPAPI. It is not transmitted to our servers.

**Development and testing:** We do not use production user data in development or testing. Test builds use developer-owned accounts and locally generated test data.

## Service providers and transfers

| Provider | Data received | Purpose |
|----------|--------------|---------|
| Apple (App Store, iCloud) | Crash reports, aggregate metrics, iCloud sync | Platform services for Apple platform apps — see [Apple's privacy policy](https://www.apple.com/legal/privacy/) |
| Microsoft (Microsoft Store) | Crash reports, aggregate metrics | Platform services for Windows apps — see [Microsoft's privacy policy](https://privacy.microsoft.com) |
| Microsoft (OneDrive / Graph, for CloudAmp) | Sign-in, access to chosen music folders and the app folder | Stream the user's library — see [Microsoft's privacy policy](https://privacy.microsoft.com) |
| Email provider (support) | Support email content | Delivery and storage of support communications |

We do not use advertising networks, third-party analytics SDKs, or data brokers.

## Retention and deletion

| Data | Retention | Deletion method |
|------|-----------|----------------|
| Crash and diagnostic data | Per platform policies (Apple / Microsoft) | Opt out varies by platform — see Privacy Policy |
| Store metrics | Per platform policies (Apple / Microsoft) | Not configurable |
| Support emails | Up to 2 years from last contact | Email request to [support@kostersitz.com](mailto:support@kostersitz.com) |
| App data (saves, settings, playlists) | Until app is deleted or storage is cleared | Delete app, or clear via device/system app settings |
| CloudAmp sign-in token | Until you sign out or the app is deleted | Sign out in the app, or revoke access at account.microsoft.com |

## Data requests and incidents

**Access, correction, export, or deletion requests:** Email [support@kostersitz.com](mailto:support@kostersitz.com) with the subject "Data Request." Include your name and a description of your request. We will verify your identity, respond within 30 days, and complete eligible requests within 45 days.

**Suspected data incidents:** If we become aware of unauthorized access to personal data we control (primarily support communications), we will assess the scope, contain the incident, and notify affected individuals as required by applicable law. Contact: [support@kostersitz.com](mailto:support@kostersitz.com).

## Contact

Questions about data handling: [support@kostersitz.com](mailto:support@kostersitz.com)
