# ROS 2 Documentation

**Generated:** 2026-05-16
**Commit:** 0ab5bbbf
**Branch:** rolling
**Fork:** `git@github.com:HamedGhoochanian/ros2_documentation.git`
**Upstream:** `https://github.com/ros2/ros2_documentation`

## Overview

Fork of the ROS 2 documentation sources (Sphinx/RST, built to `https://docs.ros.org/en`). This repo exists so agents can navigate docs locally via AGENTS.md indices instead of fetching rendered web pages.

## Structure

```text
./
|-- source/                    # All documentation content (~708 files)
|   |-- Concepts/              #   High-level conceptual explanations
|   |-- How-To-Guides/         #   Task-oriented "how do I..." guides
|   |-- Installation/          #   Platform-specific install instructions
|   |-- The-ROS2-Project/     #   Governance, contributing, roadmap
|   |-- Tutorials/             #   Step-by-step hands-on learning (~464 files)
|   |-- Releases/              #   Distribution release notes & changelogs
|   |-- Related-Projects/      #   Third-party/ecosystem project docs
|   |-- index.rst              #   Root toctree entry point
|   |-- First-Steps.rst        #   Curated beginner learning path
|   |-- Glossary.rst           #   ROS terminology definitions
|   |-- About-ROS.rst          #   High-level ROS ecosystem intro
|   |-- Contact.rst            #   Support channels & etiquette
|   |-- Citations.rst          #   Academic citation info
|   |-- Package-Docs.rst       #   Per-package documentation index
|   |-- _static/               #   Sphinx static assets (CSS, JS)
|   |-- _templates/            #   Sphinx Jinja2 template overrides
|   `-- images/                #   Shared image assets
|-- plugins/                   # Custom Sphinx extensions (Python)
|-- test/                      # Unit tests (YAML validation, macros)
|-- docker/                    # Reproducible build Dockerfile
|-- conf.py                    # Sphinx configuration + custom macros/plugins
|-- Makefile                   # Build, lint, test, spellcheck targets
|-- requirements.txt           # Python dependencies
|-- constraints.txt            # Pinned dependency versions
|-- setup.py                   # sphinx-multiversion package
`-- .github/                   # CI workflows, issue/PR templates
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| Find docs about a ROS 2 concept | `source/Concepts/` | Basic/Intermediate/Advanced subdirs |
| Find a how-to guide | `source/How-To-Guides/` | 30+ task-oriented guides |
| Find install instructions | `source/Installation/` | Ubuntu, Windows, RHEL, source builds |
| Find tutorials | `source/Tutorials/` | Beginner → Advanced, Demos, Misc |
| Find release notes | `source/Releases/` | Per-distro changelogs |
| Find project governance | `source/The-ROS2-Project/` | Contributing, roadmap, features |
| Find related ecosystem projects | `source/Related-Projects/` | Gazebo, Nav2, MoveIt, micro-ROS |
| Understand the build system | `conf.py` | Sphinx config, macros, extensions |
| Understand plugins | `plugins/` | Custom Sphinx extensions |

## Conventions

- Documentation is written in **reStructuredText (`.rst`)** using Sphinx.
- Top-level RST files (e.g., `Concepts.rst`, `Tutorials.rst`) act as toctree entry points — they `.. include::` or `.. toctree::` into their subdirectory.
- Custom macros in RST source: `{DISTRO}`, `{DISTRO_TITLE}`, `{interface(pkg/msg/Type)}`, `{package(pkg_name)}` — expanded at build time by `conf.py`.
- Sphinx `:orphan:` metadata is used on standalone RST pages not linked from a toctree.
- URL redirects defined via `.. redirect-from::` directive in RST files.
- Images are typically placed in an `images/` subdirectory next to their RST file.
- One sentence per line enforced for `.rst` and `.md` files (via `sphinxlint`).
- CI treats Sphinx warnings as errors (`-W` flag).

## Commands

```bash
make html              # Build single-version HTML docs
make multiversion      # Build multi-version HTML (all distro branches)
make test              # Run doc8 RST linting
make test-tools        # Run Python unit tests (pytest)
make lint              # Run sphinxlint
make spellcheck        # Run codespell on .rst and .md files
make linkcheck         # Check all external links
```

## Notes

- This is a fork — the upstream is `ros2/ros2_documentation`. Keep `conf.py` and build config in sync when rebasing.
- Not all distro branches are present locally. `git branch -a` to see available versions.
- The Tutorials section is the largest (~464 files, ~85 subdirs) — navigate via `source/Tutorials/AGENTS.md`.
