# source/Tutorials/

## Overview

The largest documentation section (~464 files, ~85 subdirs). Step-by-step hands-on tutorials progressing from beginner to advanced.

## Structure

```text
Tutorials/
|-- Beginner-CLI-Tools/         # ~10 subdirs: turtlesim, nodes, topics, services, params, actions, launch, recording, rqt_console
|-- Beginner-Client-Libraries/  # ~14 files: workspace, colcon, first package, custom interfaces, ros2doctor, pub/sub, services, pluginlib
|-- Intermediate/               # ~15 subdirs: composition, actions, launch, monitoring, rosdep, RViz, testing, tf2, URDF, composable nodes, async, YAML, node interfaces
|-- Advanced/                   # ~20 files/subdirs: allocators, lint, RMW impl, discovery, security, simulators, tracing, bag, topic keys
|-- Demos/                      # ~12 files: action introspection, content filtering, dummy robot, GPU transport, intra-process, logging, managed nodes, QoS, real-time, service introspection
|-- Miscellaneous/              # ~5 files: realtime kernel, Eclipse, IBM Cloud deployment
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| CLI basics | `Beginner-CLI-Tools/` | Start here for ROS 2 CLI new users |
| Client library basics | `Beginner-Client-Libraries/` | Creating packages, pub/sub, services in C++/Python |
| Intermediate topics | `Intermediate/` | Composition, testing, tf2, URDF, launch, RViz |
| Advanced topics | `Advanced/` | Security, simulators, tracing, custom RMW |
| Demo applications | `Demos/` | Real-time, QoS, intra-process, logging |
| Special topics | `Miscellaneous/` | Realtime kernel, IDE setup, cloud deployment |
| Entry point | `source/Tutorials.rst` | Toctree linking all tutorial groupings |

## Conventions

- Each tutorial typically has its own subdirectory with an RST file plus `images/`, `launch/`, or `resources/` subdirs.
- Beginner-CLI-Tools lessons are one subdir per concept (e.g., `Beginner-CLI-Tools/Turtlesim/`, `Beginner-CLI-Tools/Nodes/`).
- Intermediate/ subdirs often contain multiple RST files for a topic area (e.g., `Intermediate/Tf2/` has 17 files).
- Advanced/Security/ has 8 files covering access controls, deployment, keystore, traffic examination.
- Advanced/Simulators/ has subdirs for Gazebo, Webots, MVSim.
