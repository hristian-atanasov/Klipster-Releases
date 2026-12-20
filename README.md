# Klipster Releases

Installers for Klipster, a clipboard manager for Windows.

## Install

1. Open the [latest release](https://github.com/hristian-atanasov/Klipster-Releases/releases/latest).
2. Download `Klipster-<version>.exe` and run it.

- **Modes:** Setup installs for the current user by default, with no admin
  rights. It can also install for all users.
- **Requirements:** 64-bit Windows (x64, and Windows 11 on Arm). Setup brings
  its own .NET runtime.
- **Not code-signed:** Windows SmartScreen may warn before the installer runs.

## Updates

Klipster checks this repository for a newer version about once a day, and
offers it the next time its popup opens. Two controls change this:

- **Settings → "Check for updates automatically":** turns the daily check off.
- **About → "Check for Updates":** checks right away.

## Layout

The installers live only on the [releases](https://github.com/hristian-atanasov/Klipster-Releases/releases),
not in the repository. Each release carries two assets:

| Asset | Holds |
|---|---|
| `Klipster-<version>.exe` | The installer |
| `latest.json` | The release's manifest: `version`, `date`, `url` and `sha256` |

Klipster reads `latest.json` from the release marked Latest.
