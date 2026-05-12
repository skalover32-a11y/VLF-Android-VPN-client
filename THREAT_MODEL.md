# Threat Model

A formal independent third-party security audit has not yet been completed.

## Assets

- Subscription/profile links and VPN credentials.
- Android VPN permission and tunnel configuration.
- Split-tunnel app/domain rules.
- Local logs and diagnostics.
- APK release artifacts and signing chain.

## Threats

- Credential leakage in logs/screenshots.
- Malicious subscription/profile input.
- APK/release asset compromise.
- Unsafe config update behavior.
- Local attacker on a compromised device.

## Recommended Improvements

- Publish APK signing/checksum details.
- Document source commit provenance for each release.
- Document log redaction and local storage behavior.
- Add public security contact.

## Non-Goals

- Full private source-code audit from this repository alone.
- DDoS mitigation.
- Service-level retention policy.
