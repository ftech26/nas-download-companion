---
layout: default
title: Privacy Policy — NAS Download Companion
---

# Privacy Policy — NAS Download Companion

Last updated: 17 December 2026.

**Controller / developer:** Fonzotech — contact: fonzotech@proton.me.

NAS Download Companion is an independent browser extension to manage the Download Center of your own UGREEN NAS (UGOS Pro). **It is not affiliated with, endorsed by or sponsored by UGREEN.**

## Summary

- The extension **does not collect personal data** and **has no servers of its own**: there is no developer backend.
- **No telemetry, analytics, advertising or tracking.**
- Network requests go **only to the NAS you configure** (and, if you choose UGREENlink mode, to `ug.link` to look up your NAS address).
- Nothing is sold, shared or transferred to third parties by the developer.

## Data handled and where it stays

| Data | Purpose | Where it is stored |
|---|---|---|
| NAS name, address and connection mode | Connect to your NAS | The extension's local storage, on your device |
| OpenCLI Access Token or NAS username/password | Authenticate to your NAS | By default only in the browser's session memory (lost when the browser closes). If you enable the vault, it is kept encrypted (AES-GCM, key derived from your passphrase) in local storage. Never written in clear text to disk and never sent to third parties |
| Settings (destination folder, theme, language, options) | Make the extension work | The extension's local storage |
| Download list and state history (up to 200 entries, configurable retention) | Show your history | The extension's local storage; download data is read from your NAS |
| User-defined categories | Organise downloads | The browser's local storage |
| Links you select or that are collected from pages | Send them to your NAS | Processed on your device and sent only to your NAS when you ask. Automatic magnet-link detection is off until you enable it, and only works on sites you authorise |

This data stays on your device and your NAS. The developer has no access to it.

## Browser permissions

The extension asks only for the permissions its features need (storage, timers for periodic refresh, context menu, access to the active tab on your action, script injection to collect links). **Optional** permissions (notifications, download interception, site access) are requested only when you enable the related feature and can be revoked at any time in your browser settings.

## Third-party services

- **Your UGREEN NAS**: credentials and commands are sent over HTTPS to the NAS you configured. How the NAS handles data is governed by UGREEN's terms and your own setup.
- **UGREENlink (`ug.link`)**: only if you choose this mode, the extension contacts `ug.link` to look up the NAS address. No credentials are sent.

## Retention and deletion

Data stays until you delete it. Removing a NAS from the extension deletes its configuration, history and related secrets. Uninstalling the extension deletes all local data.

## Security

HTTPS only, no remote code, no `eval`, restrictive content security policy, secrets redacted from error messages and logs, commands accepted only from the extension's own pages.

## Children

The extension is not directed at children and collects no data.

## Your rights

Because the developer neither collects nor stores personal data, there is nothing to export or erase on the developer's side. You can delete local data at any time by removing the NAS or uninstalling the extension. Questions: fonzotech@proton.me.

## Changes

Any changes will be published on this page with a new update date.
