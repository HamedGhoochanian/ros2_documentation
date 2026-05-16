# source/

## Overview

All documentation content for the ROS 2 docs site. Contains 7 major sections plus top-level pages (index, about, glossary, etc.).

## Structure

```text
source/
|-- index.rst               # Root toctree — the entry point for the entire docs site
|-- Concepts/                # High-level conceptual explanations (~42 files)
|-- How-To-Guides/           # Task-oriented guides (~61 files)
|-- Installation/            # Platform-specific install instructions (~34 files)
|-- The-ROS2-Project/       # Project governance, contributing, roadmap (~28 files)
|-- Tutorials/               # Step-by-step hands-on learning (~464 files)
|-- Releases/                # Distribution release notes & changelogs (~46 files)
|-- Related-Projects/        # Third-party/ecosystem project docs (~13 files)
|-- First-Steps.rst          # Curated beginner learning path
|-- Glossary.rst             # ROS terminology definitions
|-- About-ROS.rst            # High-level ROS ecosystem intro
|-- Contact.rst              # Support channels & etiquette
|-- Citations.rst            # Academic citation info
|-- Package-Docs.rst         # Per-package documentation index
|-- _static/                 # Sphinx static assets (custom.css, adopters.css, adopters.js)
|-- _templates/              # Sphinx Jinja2 overrides (page.html, versions.html)
`-- images/                  # Shared image assets (ROS-ecosystem.gif)
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| Find concepts docs | `Concepts/` | Basic/Intermediate/Advanced |
| Find how-to guides | `How-To-Guides/` | 30+ guides + launch/ release/ migrate subdirs |
| Find install instructions | `Installation/` | Per-platform + alternatives, RMW configs |
| Find project info | `The-ROS2-Project/` | Contributing, governance, adopters, roadmap |
| Find tutorials | `Tutorials/` | Beginner → Advanced + Demos + Misc |
| Find release notes | `Releases/` | Per-distro changelogs |
| Find ecosystem projects | `Related-Projects/` | Intel, NVIDIA, Foxglove, Phantom Bridge |
| Find the doc entry point | `index.rst` | Root toctree with all sections |
| Find learning path | `First-Steps.rst` | Curated path: prerequisites → install → CLI → libs |
| Find glossary | `Glossary.rst` | ROS terminology A-Z |
