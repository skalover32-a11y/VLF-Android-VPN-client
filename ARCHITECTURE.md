# Architecture

This repository is a release/documentation repository for the Android VLF VPN client.

A formal independent third-party security audit has not yet been completed.

The README describes an Android VPN client with encrypted tunnel, kill-switch, auto-reconnect, multi-server routing, TUN support, split tunneling and automatic config updates. Source code is not present here, so internal implementation details cannot be verified from this repository.

## Security Boundaries

- Android VPN permission boundary.
- User-provided subscription/profile config.
- Local logs and diagnostics.
- Release APK integrity and update channel.

## Known Limitations

- Source code is not available in this repository.
- Architecture details require review of the private/source repository or release build.
- Formal external audit is not completed yet.
