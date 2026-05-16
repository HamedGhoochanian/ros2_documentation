# source/Installation/

## Overview

Platform-specific ROS 2 installation instructions. Covers binary packages, source builds, and RMW implementation setup.

## Structure

```text
Installation/
|-- Alternatives/               # 8 files: Ubuntu development setup, Ubuntu-dev-setup-pixi, macOS, RHEL, Windows, Ubuntu binary, RHEL binary, latest dev setup
|-- RMW-Implementations/        # DDS (CycloneDDS, Fast-DDS, GurumDDS, Connext) + Non-DDS (Zenoh)
|-- (top-level RSTs)           # Ubuntu-debs, Windows-binary, RHEL-RPMs, alternatives entry, maintaining source checkout, testing, RMW entry, mirrors
`-- images/                     # Shared image assets
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| Ubuntu deb install | `Ubuntu-Install-Debs.rst` | Mainstream install method |
| Windows binary install | `Windows-Install-Binary.rst` | Windows users |
| RHEL RPM install | `RHEL-Install-RPMs.rst` | RHEL/Fedora users |
| Source build (Ubuntu) | `Alternatives/Ubuntu-Development-Setup.rst` | Building from source |
| Source build (macOS) | `Alternatives/macOS-Development-Setup.rst` | macOS users |
| Source build (RHEL) | `Alternatives/RHEL-Development-Setup.rst` | RHEL source build |
| Source build (Windows) | `Alternatives/Windows-Development-Setup.rst` | Windows source build |
| RMW configuration | `RMW-Implementations/` | DDS and Zenoh setup |
| Install verification | `Testing.rst` | Post-install smoke test |
| Entry point | `source/Installation.rst` | Platform support matrix + install choice guide |
