<p align="center">
  <img src="assets/armourxsports-logo.png" alt="ArmourXSports" width="304">
</p>

# POS releases

This public repository contains Windows installer artifacts and automatic-update metadata for ArmourXSports POS. Application source code and operational credentials are not published here.

## Download

Open [Releases](https://github.com/techno101/axs_pos_releases/releases) and download the newest `ArmourXSports-POS-Setup-<version>.exe`.

Prerelease installers are intentionally unsigned and may show a Windows SmartScreen warning. Only install a prerelease when ArmourXSports has asked you to test that exact version.

## Verify a download

Each release publishes a SHA-256 checksum. In PowerShell:

```powershell
Get-FileHash .\ArmourXSports-POS-Setup-<version>.exe -Algorithm SHA256
```

The displayed hash must exactly match the checksum in the release notes. If it does not match, delete the installer and contact ArmourXSports.

The application connects only to the ArmourXSports Operations API and receives managed update notifications from this repository.
