# Cielim Wiki

An open-source, high-performance, photorealistic camera emulator for space applications. Cielim is developed by the [[Laboratory for Atmospheric and Space Physics](https://lasp.colorado.edu/)](https://lasp.colorado.edu/) (LASP) at the University of Colorado Boulder for research in astrodynamics and spacecraft mission development and analysis.

---

## Introduction

Cielim is a camera emulation tool that models both the space environment and camera systems to generate photometrically calibrated images. The name combines "Ciel" (French for sky) with "im" (image).

---

## Key Features

* **Real-time and faster-than-real-time simulation** capability
* **Reconfigurable Python interface** over a high-performance C/C++ core
* **Native Monte Carlo engine** for repeatable statistical studies
* **Integrated unit testing and validation** support
* **Hardware-in-the-loop compatibility** for system integration testing
* **Cross-platform support** (Linux, Windows, macOS)

---

## Use Cases

### Astrodynamics Research
Image generation for developing computer vision algorithms including:
- Terrain Relative Navigation (TRN)
- Simultaneous Localization and Mapping (SLAM)
- Autonomous and ground-based optical navigation systems

### Mission Development
- **Scientific observation prediction** for mission planning
- **Closed-loop validation and verification** of Guidance, Navigation, and Control (GN&C) algorithms
- **Fast image generation** (<0.1s per image) enabling Monte Carlo analysis
- **Open-loop image generation** for machine learning dataset creation

---

## Who Uses Cielim

Cielim serves a diverse user community including:
* Startup space companies
* Academic research laboratories
* Space mission analysts and contractors
* Government space agencies

---

## Design Goals

### Speed
Leveraging GPU acceleration and Unreal Engine 5 capabilities, Cielim is designed as a Monte Carlo-capable tool for rapid image generation.

### Scriptability
As a standalone application, Cielim provides a comprehensive Python interface for programmatic control and automation.

### Server Capability
Cielim uses a ZMQ interface with Protocol Buffers as the marshalling format. Except for large assets (e.g., shape models), all parameters are transmitted through the ZMQ interface, making it application-agnostic and suitable for distributed systems.

### Cross-Platform Compatibility
Full support for Linux, Windows, and macOS operating systems.

### Validation and Testing
Comprehensive unit and scenario testing ensure reliability and accuracy.

---

## Getting Started

Ready to install? Head to the [Installation Guide](https://github.com/lasp/cielim/wiki/Home/_edit#installation) to begin using Cielim.

