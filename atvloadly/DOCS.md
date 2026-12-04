# atvloadly for Home Assistant OS

This repository packages the upstream [atvloadly](https://github.com/bitxeno/atvloadly) Docker image as a Home Assistant add-on. The current test build uses upstream **v0.8.8** and targets **Home Assistant OS on amd64**.

The add-on adds Avahi and D-Bus inside its container and starts the original atvloadly service. The upstream application and its web interface are maintained by the original project; this repository provides the Home Assistant packaging and runtime integration.

## Test build status

This branch is a prerelease for validating upstream atvloadly v0.8.8. It is intentionally versioned separately from the stable add-on release. Do not promote it to the stable branch until startup, discovery, authentication, installation, and persistent-state behavior have been tested on Home Assistant OS.

## Installation

1. In Home Assistant, open **Settings → Apps** (or **Add-ons**, depending on the Home Assistant version).
2. Open the app-store menu and choose **Repositories**.
3. Add this repository using the test branch URL:

   `https://github.com/akmkaio/atvloadly#update/v0.8.8`

4. Refresh the store, find **atvloadly**, and install the prerelease.
5. Start the app and open its web interface from the app page.

If the stable atvloadly add-on is already installed on the same Home Assistant host, stop it before starting this test build. Both use host networking, Avahi/mDNS, and port 5533; they must not run simultaneously without changing the configuration.

## Accessing the web interface

The web interface is exposed directly on the Home Assistant host at **port 5533**. The add-on does not use Home Assistant Ingress.

Open it through the app page or visit:

`http://HOME_ASSISTANT_IP:5533`

Replace `HOME_ASSISTANT_IP` with the address of your Home Assistant host.

## Network discovery and requirements

- The add-on uses host networking so Apple TV discovery over multicast DNS (mDNS) can work.
- Avahi discovers network interfaces automatically. Its configuration keeps service browsing enabled but disables publication of the add-on's own mDNS records.
- A private D-Bus and Avahi daemon run inside the container. The add-on does not mount undocumented Home Assistant OS host sockets.
- Home Assistant and the Apple TV should be reachable on the same LAN or on networks where multicast DNS discovery is correctly relayed.
- VLAN isolation, Wi-Fi client isolation, multicast filtering, or firewall rules may prevent discovery even when ordinary IP connectivity works.

The add-on requires the `NET_RAW` capability for its network discovery/runtime requirements. It is built for amd64; other architectures are not currently declared as supported.

## Pairing and installing apps

1. On the Apple TV, open **Settings → Remotes and Devices → Remote App and Devices** and enter pairing mode.
2. Open the atvloadly web interface. The Apple TV should appear as an available device when discovery is working.
3. Select the Apple TV and follow the pairing instructions.
4. After pairing, select the connected device and use the installation page to upload an IPA.
5. Follow the upstream interface for signing and installation options.

For details about supported signing methods, Apple Account requirements, and upstream features, consult the [official atvloadly documentation](https://github.com/bitxeno/atvloadly).

## Apple Account and security

- Consider using a dedicated Apple Account for sideloading rather than an account used for personal iCloud data.
- Protect access to Home Assistant and the atvloadly web interface.
- atvloadly does not provide built-in web-interface authentication. Because the service listens on the host network, port 5533 may be reachable by other devices on your LAN.
- Do not forward port 5533 directly to the public internet. Use trusted networks and firewall rules.
- Treat logs and backups as sensitive: they may contain device, account, pairing, or signing-related information.

## Persistent data and backups

Home Assistant stores the add-on's persistent data in its `/data` volume. This includes atvloadly's database, configuration, pairing information, and deployment/signing key material.

- Back up the add-on data before upgrading, reinstalling, or migrating the add-on.
- Do not delete the add-on's data when removing or reinstalling it if you need to preserve pairing and signing identity.
- A separately installed beta repository entry has its own add-on data volume. It does not automatically reuse the stable add-on's `/data` contents.
- Do not copy data between stable and beta versions until compatibility has been considered and a backup exists.

## Updating

This test branch pins the upstream container image to a specific release. Updating the upstream version requires changing the `FROM` line in `atvloadly/Dockerfile`, updating the add-on version in `atvloadly/config.yaml`, documenting the change in `CHANGELOG.md`, and building/testing a new image.

The beta image is published with its version-specific tag. The stable `latest` tag is reserved for the stable branch.

## Troubleshooting

**Apple TV is not detected**
- Confirm that the Apple TV and Home Assistant are on the same LAN or have working mDNS reflection.
- Check VLAN, Wi-Fi client isolation, multicast filtering, and firewall settings.
- Inspect the add-on logs for Avahi or D-Bus startup errors.

**The web interface does not open**
- Confirm that the add-on is running.
- Check that port 5533 is not already occupied by another service or by the stable atvloadly add-on.
- Try opening `http://HOME_ASSISTANT_IP:5533` directly from a device on the LAN.

**Apple Account login or 2FA fails**
- Check the upstream atvloadly documentation and the add-on logs.
- Avoid repeated rapid login attempts.
- Do not disable Apple account security protections as a routine troubleshooting step. If an authentication issue requires changing an account security setting, understand the implications and restore the intended protection afterward.

**Installation fails**
- Confirm that the IPA is valid and compatible with the target Apple TV/tvOS.
- Review the upstream interface and logs for signing, pairing, or device-endpoint errors.
- Test with a small known-good IPA before concluding that the Home Assistant wrapper is responsible.

## Upstream project

- Source code and releases: [bitxeno/atvloadly](https://github.com/bitxeno/atvloadly)
- Current upstream release used by this test build: [v0.8.8](https://github.com/bitxeno/atvloadly/releases/tag/v0.8.8)
- Home Assistant wrapper and test branch: [akmkaio/atvloadly](https://github.com/akmkaio/atvloadly/tree/update/v0.8.8)
