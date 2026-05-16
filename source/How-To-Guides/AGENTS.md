# source/How-To-Guides/

## Overview

Task-oriented modular guides answering "How do I...?" questions. Aimed at users who already know ROS 2 basics and need to accomplish specific tasks.

## Structure

```text
How-To-Guides/
|-- launch/              # 9 files: Python/XML/YAML launch examples, composition
|-- Migrating-from-ROS1/ # 10 files: CPP, Python, interfaces, launch, package.xml, parameters migration
|-- Releasing/           # 12 files: first-time release, releasing a package, index your packages, release track, subsequent releases + 6 RST includes
|-- (30 top-level RSTs)  # Various: install troubleshooting, DDS tuning, cross-compilation, Docker, ZeroCopy, QoS, IDE setup, etc.
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| Launch file examples | `launch/` | Python, XML, YAML formats |
| ROS 1 → ROS 2 migration | `Migrating-from-ROS1/` | Per-language and per-feature migration guides |
| Package releasing | `Releasing/` | Full release workflow docs |
| DDS/RMW configuration | Top-level RSTs | `DDS-Tuning.rst`, `Working-with-multiple-RMW-implementations.rst` |
| Cross-compilation | Top-level RSTs | `Cross-compilation.rst` |
| Docker setup | Top-level RSTs | `Docker-and-VSCode.rst`, `Run-2-nodes-in-a-single-docker-container.rst` |
| ZeroCopy / Loaned messages | Top-level RSTs | `Zero-Copy-using-the-Loaned-Messages-API.rst` |
| Entry point | `source/How-To-Guides.rst` | Toctree listing all guides |
