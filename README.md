<div align="center">

<a href="https://mapier.ai/pod/console"><img src="https://mapier.ai/pod/console/opengraph-image" alt="Mapier Pod Console. Every agent's work, shared. One list for every agent session, and one click moves a long run to a sandbox." width="100%"></a>

# Mapier Pod Console

**Where a team shares agent sessions and sends long runs and swarms to sandboxes.**

[![Download for macOS, Apple Silicon](https://img.shields.io/badge/macOS-Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white)](https://pod.mapier.ai/releases/download/mapier-pod-console-macos-aarch64.dmg)
[![Download for Linux, x64](https://img.shields.io/badge/Linux-x64-000000?style=for-the-badge&logo=linux&logoColor=white)](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.tar.gz)
[![Open in browser](https://img.shields.io/badge/Web-Open%20in%20browser-006dde?style=for-the-badge)](https://pod.mapier.ai/console)

[![Newest release](https://img.shields.io/github/v/release/Mapier-Labs/pod-console-releases?style=flat-square&label=release&color=000000)](../../releases/latest)
[![Alpha](https://img.shields.io/badge/status-alpha-006dde?style=flat-square)](https://mapier.ai/pod/console/download)
[![Website](https://img.shields.io/badge/mapier.ai-000000?style=flat-square)](https://mapier.ai/pod/console)
[![Discord](https://img.shields.io/badge/Discord-000000?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/kufxuDw4hq)

[Download](#download) · [Install](#install) · [Verify a download](#verify-a-download) · [Files in a release](#files-in-a-release) · [Where to go next](#where-to-go-next)

</div>

Pod Console runs on your desktop, in a terminal or in your browser. The desktop app updates itself and installs `mpod`, the runtime your agents' terminals run on. The app is in alpha.

This repository holds the release files: the desktop app, `mpod`, their checksums and release notes. It has no source code; the source is private.

## Download

Every link is the newest release.

| System | Needs | Download |
| --- | --- | --- |
| **macOS** | A Mac with Apple Silicon. Signed and notarized. | [`mapier-pod-console-macos-aarch64.dmg`](https://pod.mapier.ai/releases/download/mapier-pod-console-macos-aarch64.dmg) |
| **Linux, x86_64** | glibc 2.28 or newer, with libxcb and libxkbcommon. | [`mapier-pod-console-linux-x86_64.tar.gz`](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.tar.gz) |
| **Linux, ARM64** | glibc 2.28 or newer, with libxcb and libxkbcommon. | [`mapier-pod-console-linux-aarch64.tar.gz`](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-aarch64.tar.gz) |
| **Debian, Ubuntu** | Debian 12, Ubuntu 22.04 or newer. | [`.deb` for x86_64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.deb), [for ARM64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-aarch64.deb) |
| **Fedora, Rocky Linux** | Fedora 41, Rocky Linux 8 or newer. | [`.rpm` for x86_64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.rpm), [for ARM64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-aarch64.rpm) |
| **Linux, one file** | The AppImage needs glibc 2.28 or newer, FUSE 3, libEGL or a Vulkan driver, and libxkbcommon-x11 on X11. The Flatpak needs Flatpak, and fetches its runtime from Flathub. | [`.AppImage` for x86_64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.AppImage), [for ARM64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-aarch64.AppImage)<br>[`.flatpak` for x86_64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.flatpak), [for ARM64](https://pod.mapier.ai/releases/download/mapier-pod-console-linux-aarch64.flatpak) |
| **Linux, `mpod` alone** | x86_64 or ARM64 | [`mpod-linux-x86_64.tar.gz`](https://pod.mapier.ai/releases/download/mpod-linux-x86_64.tar.gz), [`mpod-linux-aarch64.tar.gz`](https://pod.mapier.ai/releases/download/mpod-linux-aarch64.tar.gz) |
| **Windows** | Coming later. | [Use the console in your browser](https://pod.mapier.ai/console) meanwhile. |

The [download page](https://mapier.ai/pod/console/download) has the same files. Older versions are under [Releases](../../releases).

## Install

### macOS

1. Open `mapier-pod-console-macos-aarch64.dmg` and drag the blades onto the windmill. `Mapier Pod Console.app` goes in Applications.
2. Open the app. Its setup screen installs `mpod`.

### Linux

One command downloads the newest release for x86_64 or ARM64, checks it and installs it:

```sh
curl -fsSL https://pod.mapier.ai/console/install.sh | sh
```

Run it as yourself, not as root: it adds the launcher entry and runs `mpod` as a user service. On X11 the app also needs libxkbcommon-x11, and the installer tells you if it is missing. To check and install the archive by hand, see [Verify a download](#verify-a-download).

To install `mpod` without its service, end the command with `| sh -s -- --no-service`. To remove the app, end it with `| sh -s -- --uninstall`; `mpod` stays.

On Debian, Ubuntu, Fedora or Rocky Linux you can install the package instead. It adds Mapier's repository, so your system's updates bring new versions:

```sh
sudo apt install ./mapier-pod-console-linux-x86_64.deb   # Debian, Ubuntu
sudo dnf install ./mapier-pod-console-linux-x86_64.rpm   # Fedora, Rocky Linux
```

Use one way only. If you used the first command, remove the app and its `mpod` before you install the package. This ends the terminals that run in `mpod`; your settings stay:

```sh
curl -fsSL https://pod.mapier.ai/console/install.sh | sh -s -- --uninstall
curl -fsSL https://pod.mapier.ai/releases/mpod/install.sh | sh -s -- --uninstall
```

### `mpod` alone, on a server

One command downloads `mpod`, checks it and runs it as a service:

```sh
curl -fsSL https://pod.mapier.ai/releases/mpod/install.sh | sh
```

For the binary only, with no service:

```sh
curl -fsSL https://pod.mapier.ai/releases/mpod/install.sh | sh -s -- --no-service
```

### In your browser

The same console, with nothing to install: [pod.mapier.ai/console](https://pod.mapier.ai/console).

### Updates

The desktop app updates itself and `mpod`. If you installed the `.deb` or the `.rpm`, `apt` or `dnf` updates both. For an AppImage or a Flatpak, download the new file. To update `mpod` yourself, run `mpod update`; your terminals keep running.

On a server, `mpod` installed with its service updates itself every hour. To turn that off, end its install command with `| sh -s -- --no-auto-update`.

## Verify a download

Each release has one `SHA256SUMS` file, with the SHA-256 of every other file in it. Use the one from the same release as your download. `--ignore-missing` skips the files you did not download.

**macOS**, in the folder you downloaded to:

```sh
curl -fsSLO https://pod.mapier.ai/releases/download/SHA256SUMS
shasum -a 256 --ignore-missing -c SHA256SUMS
```

**Linux**, which unpacks and installs the app only if the archive matches. On ARM64, write `aarch64` for `x86_64`:

```sh
curl -fsSLO https://pod.mapier.ai/releases/download/mapier-pod-console-linux-x86_64.tar.gz
curl -fsSLO https://pod.mapier.ai/releases/download/SHA256SUMS

sha256sum --ignore-missing -c SHA256SUMS &&
  tar -xzf mapier-pod-console-linux-x86_64.tar.gz &&
  ./mapier-pod-console/install.sh
```

A good download prints its name and `OK`. If it prints `FAILED`, do not install it: download both files again.

## Files in a release

| File | What it is |
| --- | --- |
| `mapier-pod-console-macos-aarch64.dmg` | The macOS installer |
| `mapier-pod-console-linux-*.tar.gz` | The Linux app, for x86_64 and ARM64 |
| `mapier-pod-console-linux-*.deb`, `*.rpm` | The Linux app and `mpod` as a package |
| `mapier-pod-console-linux-*.AppImage`, `*.flatpak` | The Linux app as one file |
| `mpod-*.tar.gz` | `mpod` alone, one archive per system |
| `app-install.sh` | The one-line installer for the Linux app |
| `install.sh` | The installer for `mpod` alone |
| `SHA256SUMS` | The checksums of every other file |
| `changelog.md` | What changed, release by release |
| `mapier-pod-console-macos-aarch64.tar.gz` | The macOS app, for the app's own updater |
| `apt-*`, `rpm-*`, `mapier-pod-console.asc`, `mapier-pod-console.pgp` | The package repository for apt and dnf, and its key |
| `*-manifest.json` | What the updaters read |

"Source code" on a release is this repository, made by GitHub. It is not the app's source.

The file names carry no version, so `https://pod.mapier.ai/releases/download/<file>` is always the newest release's. [pod.mapier.ai/releases](https://pod.mapier.ai/releases/) leads to every release.

## Where to go next

- [Pod Console](https://mapier.ai/pod/console): what it is and what it does
- [Release notes](../../releases): what changed in each version
- [Mapier Pod](https://mapier.ai/pod): computers and phones for agents
- [Discord](https://discord.gg/kufxuDw4hq): the community
- [Report a bug](../../issues/new/choose) in this repository's issues

<div align="center">

[mapier.ai](https://mapier.ai) · [Mapier Labs on GitHub](https://github.com/Mapier-Labs)

</div>
