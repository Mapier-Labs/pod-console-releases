# Mapier Pod Console: downloads

This repository holds the release files of Mapier Pod Console, the desktop app and the `mpod` runtime it runs your terminals and agents on. It has no source code.

The download page is [mapier.ai/pod/download](https://mapier.ai/pod/download). Every release is on this repository's [Releases](../../releases) page, newest first.

## Systems

| System | Desktop app | `mpod` alone |
| --- | --- | --- |
| Linux, x86_64 (glibc 2.35 or newer, such as Ubuntu 22.04) | Yes | Yes |
| Linux, ARM64 | Not yet | Yes |
| macOS, Apple Silicon | Yes | Yes |
| Windows | Later | Later |

## Install

**Linux, in one line.** This downloads the newest release, checks its SHA-256 against the release's `SHA256SUMS`, and installs the app, its launcher entry and `mpod` as a user service. You don't need root. The one-liner starts with v0.1.2.

```sh
curl -fsSL https://pod.mapier.ai/console/install.sh | sh
```

To install without `mpod`'s service, run `… | sh -s -- --no-service`. To remove the app, run `… | sh -s -- --uninstall`.

**Linux, by hand.** Download and unpack the archive, then run its installer:

```sh
curl -fsSL https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.tar.gz | tar -xz
./mapier-pod-console/install.sh
```

**macOS.** Download [mapier-pod-console-macos-aarch64.dmg](https://pod.mapier.ai/releases/download/mapier-pod-console-macos-aarch64.dmg). It is signed and notarized. Open it and drag the blades onto the windmill, which puts the app in Applications. The app's setup screen installs `mpod`.

**A server, `mpod` alone (Linux or macOS).** This downloads `mpod`, checks it, and runs it as a service:

```sh
curl -fsSL https://pod.mapier.ai/releases/mpod/install.sh | sh
```

## Check a download

Each release has a `SHA256SUMS` file with the SHA-256 of every file in it. From v0.1.2, the release notes also end with a **Checksums** block that lists the same lines. Download `SHA256SUMS` beside your file, then run:

```sh
sha256sum -c --ignore-missing SHA256SUMS                                  # Linux
grep mapier-pod-console-macos-aarch64.dmg SHA256SUMS | shasum -a 256 -c   # macOS
```

Each check should print `OK`. If one doesn't, delete the file and download it again.

## Updates

The app checks for a new release every hour and updates itself on the next restart. `mpod update` updates the runtime.

## Links

- Download page: [mapier.ai/pod/download](https://mapier.ai/pod/download)
- Docs: [docs.mapier.ai/pod](https://docs.mapier.ai/pod), starting with the [quickstart](https://docs.mapier.ai/pod/guides/get-started/quickstart)
- Pod Console in a browser, nothing to install: [pod.mapier.ai/console](https://pod.mapier.ai/console)
- All releases: [pod.mapier.ai/releases](https://pod.mapier.ai/releases/)
