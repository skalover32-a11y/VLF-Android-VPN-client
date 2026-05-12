# Security Policy

This repository contains release builds, changelog/release notes and issue tracking for the official VLF Android VPN client. The README states that application source code is private.

A formal independent third-party security audit has not yet been completed. Responsible disclosure is welcome.

## Supported Versions and Branches

| Branch or version | Status |
| --- | --- |
| `main` | Documentation/release metadata support |
| Latest Android release build | Supported for user-facing security reports |
| Older release builds | Best-effort only |

TODO: define exact supported release versions.

## Reporting a Vulnerability

- Security contact: TODO: add public security contact
- Include app version, Android version, device model and reproduction steps.
- Redact logs, subscription links, profile URLs, UUIDs, tokens and private domains.

## Scope

In scope:

- Published Android release builds and documentation.
- User-facing VPN, kill-switch, reconnect, routing and config-update behavior described by README.

Out of scope unless tied to a released VLF build:

- private source-code review not present in this repository;
- social engineering;
- attacks against Google Play, Android OS or third-party providers.

## Safe Harbor

Good-faith testing is welcome when it uses your own device, accounts and synthetic profiles.
