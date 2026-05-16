# source/Concepts/

## Overview

High-level conceptual explanations of how ROS 2 works. Organized by depth: Basic, Intermediate, Advanced.

## Structure

```text
Concepts/
|-- Basic/          # 11 files: actions, client libraries, CLI tools, discovery, interfaces, launch, nodes, parameters, services, topics
|-- Intermediate/   # 12 files: buffers, composition, cross-compilation, middleware, domain ID, executors, logging, QoS, RQt, security, tf2, topic statistics
|-- Advanced/       # 3 files: build system, internal interfaces, middleware implementations
`-- images/         # Shared image assets
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| Fundamental concepts | `Basic/` | Start here: nodes, topics, services, actions, parameters |
| Intermediate concepts | `Intermediate/` | QoS, composition, executors, security, tf2 |
| Advanced concepts | `Advanced/` | Build system internals, middleware details |
| Entry point | `source/Concepts.rst` | Toctree linking all concept groupings |
