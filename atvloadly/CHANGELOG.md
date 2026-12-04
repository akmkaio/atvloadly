# Changelog

All notable changes to this Home Assistant add-on are documented here.

## 0.1.3 - 2026-12-04

### Changed
- Updated the bundled upstream atvloadly application from v0.8.2 to v0.8.8.
- Promoted the previously built beta image to the stable GHCR `latest` tag without rebuilding it.
- Preserved the previous stable image as `rollback-0.1.2` in GHCR.
- Kept the Home Assistant wrapper, private D-Bus, Avahi discovery configuration, host networking, port 5533, and persistent `/data` volume unchanged.
- Expanded the add-on documentation with installation, network, security, persistence, update, and troubleshooting guidance.

### Upstream changes included
- Improved handling of on-link LAN addresses outside the RFC 1918 ranges.
- Fixed AFC preflight to use the selected device endpoint during installation.

### Validation
- The amd64 container image build completed successfully.
- Home Assistant OS runtime validation remains pending: startup, Apple TV mDNS discovery, manual device handling, Apple Account authentication, IPA installation, and persistence after restart.

## 0.1.2-beta.1 - 2026-10-31

### Changed
- Added a prerelease build based on upstream atvloadly v0.8.2.
- Kept the Home Assistant wrapper, private D-Bus, Avahi discovery configuration, host networking, and persistent `/data` volume unchanged.
- Published this test version separately from the stable `latest` image tag.

### Testing
- Pending validation on Home Assistant OS: startup, Apple TV mDNS discovery, existing pairing data, Apple Account authentication, IPA installation, and persistence after restart.

## 0.1.1 - 2026-10-30

### Added
- Added the official atvloadly icon to the Home Assistant add-on page.

### Changed
- Reduced Avahi log verbosity by running it without debug mode.
- Configured Avahi to keep automatic interface discovery and service browsing while disabling publication of the add-on's own mDNS records.
- Kept IPv4 and IPv6 enabled; no network interface name is hard-coded.

### Notes
- The bundled upstream atvloadly application remains at version `v0.7.4`. This release updates the Home Assistant add-on wrapper, not the upstream application.
