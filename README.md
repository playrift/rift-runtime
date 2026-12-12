<p align="center">
  <img src=".github/rift-r.png" alt="Rift logo" width="160">
</p>

<h1 align="center">Rift Runtime</h1>

<p align="center">Host your game with one command.</p>

<p align="center">
  <a href="https://github.com/playrift/rift-runtime/releases/latest">Releases</a> //
  <a href="https://playrift.co/docs/rift/hosting-your-realm/">Hosting your realm</a> //
  <a href="https://playrift.co/docs/">Docs</a>
</p>

<p align="center">
  <a href="https://discord.playrift.co"><img src=".github/discord.svg" alt="Join us on Discord" width="224"></a>
</p>

**Rift Runtime hosts your Rift game as a realm.** It is one command, `rift`, that takes a game project built in
[Rift Forge](https://github.com/playrift/rift-forge) and runs it as a realm: an online RPG world that players join from
Rift Client or in the browser at [playrift.co](https://playrift.co). The runtime carries everything it needs, its own
Java runtime included, so there is nothing else to install. It runs on macOS, Linux and Windows.

A realm is your game running on a computer you choose, listed on Rift so players can join it.

This repository holds the official, signed Rift Runtime releases. It contains no source code.

## Who it is for

- **Builders** who want to run their game as a realm on their own computer, a home machine or a rented one.
- **Builders who prefer the command line**: the runtime with its builder tools (the sdk) builds, checks and runs a
  project without opening Rift Forge.

Players do not need the runtime. They join realms from Rift Client or the browser.

## Install

### macOS and Linux

```sh
curl -fsSL https://cdn.playrift.co/install.sh | bash
```

To leave your PATH alone:

```sh
curl -fsSL https://cdn.playrift.co/install.sh | bash -s -- --no-modify-path
```

### Windows

In PowerShell (64-bit, no administrator rights needed):

```powershell
irm https://cdn.playrift.co/install.ps1 | iex
```

To leave your PATH alone:

```powershell
$env:RIFT_NO_MODIFY_PATH = '1'; irm https://cdn.playrift.co/install.ps1 | iex
```

### What the installer does

1. Downloads the runtime for your platform and checks it against the SHA-256 written into the installer when the
   release was published. A file that does not match is refused before anything in it runs.
2. Runs that `rift runtime install <version> --sdk`, which downloads the release again and checks Rift's signed release record
   and every file's SHA-256. Nothing is installed unless every check passes.
3. Makes that version your default and adds rift's `bin` folder to your PATH (it says which file it changed).

Open a new terminal, then:

```sh
rift --version
```

rift's folder:

| Platform | Folder |
| --- | --- |
| macOS | `~/Library/Application Support/rift` |
| Linux | `${XDG_DATA_HOME:-~/.local/share}/rift` |
| Windows | `%LOCALAPPDATA%\rift` |

Every file is also attached to this repository's [releases](https://github.com/playrift/rift-runtime/releases), a
full mirror anyone can download and check by hand. Releases are tagged `v<version>`. To install, use the installer
above: it always downloads from cdn.playrift.co and checks every file.

### Supported platforms

| Platform | Runtime (runs realms) | Builder tools (sdk) |
| --- | --- | --- |
| macOS, Apple silicon | yes | yes |
| Linux, x86_64 | yes | yes |
| Linux, arm64 | yes | no |
| Windows, x64 | yes | yes |

On Linux arm64 the runtime runs realms (`rift run`); building a project (`rift dev`, `rift build`) needs one of the
other platforms.

## Run a realm

1. **Build your project** in Rift Forge, or from the command line in the project folder:

   ```sh
   rift build
   ```

2. **Register the realm.** Sign in at [forge.playrift.co](https://forge.playrift.co), open **My realms** and choose
   **Register a realm**. Put the realm's id and API key in your project's `.env`:

   ```sh
   REALM_ID=your-realm-id
   REALM_API_KEY=...
   ```

   Keep `.env` out of version control: the API key works like a password.

3. **Start it** in the project folder:

   ```sh
   rift run
   ```

   The realm connects out to Rift, so there is no port to open and no certificate to set up. Players reach your realm
   through the Rift platform. When it is connected it prints `Connected to Rift platform, now receiving game traffic`. Type `q` or
   press Ctrl-C to stop it; every character is saved first.

Useful `rift run` options:

| Option | What it does |
| --- | --- |
| `--require-pin` | Refuse a project that pins no runtime version. Use it in production. |
| `--install` | Install the project's pinned runtime first when it is not installed yet. |
| `--port <n>` | The port the realm listens on. |
| `--no-serve` | Run the world with no network front. |

The full guide: [Hosting your realm](https://playrift.co/docs/rift/hosting-your-realm/).

## Versions and updates

```sh
rift runtime list --available   # published versions
rift runtime install <version>  # add a version (--sdk for the builder tools)
rift runtime use <version>      # make it the default
rift runtime pin <version>      # pin a project to it
rift self update                # install the newest version and make it the default
```

A project that pins a version is always run by exactly that version. A pinned version that is not installed is an
error that names the fix, never a silent fallback.

Server plugins built for a runtime `X.Y.Z` run on that version and on every later `X.Y` patch release.

## Verify a download

The installers verify every download for you: `rift runtime install` checks each file against Rift's signed release
record (Ed25519, with the public key built into `rift`) and refuses anything that does not match, so nothing is installed
from a file that was changed.

`SHA256SUMS` lists the SHA-256 of every file in the release, for a quick check by hand. Download a file and
`SHA256SUMS` into one folder, then:

macOS:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Linux:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

Windows (PowerShell), then compare the result with the file's line in `SHA256SUMS`:

```powershell
(Get-FileHash -Algorithm SHA256 .\rift-runtime-<version>-windows-x86_64.tar.gz).Hash.ToLower()
```

## Release assets

| File | What it is |
| --- | --- |
| `install.sh` | Installer for macOS and Linux, pinned to this release |
| `install.ps1` | Installer for Windows, pinned to this release |
| `rift-runtime-<version>-<platform>.tar.gz` | The runtime: runs realms |
| `rift-sdk-<version>-<platform>.tar.gz` | The builder tools for the same version |
| `SHA256SUMS` | SHA-256 of every file in the release |

`<platform>` is `macos-arm64`, `linux-x86_64`, `linux-arm64` or `windows-x86_64`.

## Learn more

- [playrift.co](https://playrift.co): Rift, the realms and the builder docs
- [Hosting your realm](https://playrift.co/docs/rift/hosting-your-realm/)
- [Documentation](https://playrift.co/docs/)
- [Rift Forge](https://github.com/playrift/rift-forge): the game editor for Rift
- [Rift Client](https://github.com/playrift/rift-client): the game client players join realms with

## Support

Questions, feedback and bug reports: [join us on Discord](https://discord.playrift.co). More at [playrift.co](https://playrift.co).
