# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **sunnypilot**, a fork of comma.ai's **openpilot** - an open source driver assistance system. It's a self-driving car system that runs on dedicated hardware (comma three or C3X devices) in supported vehicles, providing features like adaptive cruise control, lane keeping assist, and other driver assistance functions.

**Key characteristics:**
- Fork of comma.ai's openpilot with modified behaviors
- Supports 300+ car makes and models
- Runs on dedicated hardware in vehicles
- Open source (MIT license with additional disclaimers)
- Alpha quality software for research purposes only

## Development Environment

**Primary target:** Ubuntu 24.04 (also supports macOS, Windows via WSL)

**Setup:**
```bash
# Clone repository (if needed)
git clone https://github.com/sunnyhaibin/sunnypilot.git

# Run setup script
tools/op.sh setup

# Activate Python virtual environment
source .venv/bin/activate

# Build the project
scons -u -j$(nproc)
```

**Main development tool:** `tools/op.sh` - wrapper script for common operations

## Common Development Commands

### Environment & Setup
```bash
op setup              # Install dependencies and setup environment
op check              # Check development environment
op venv               # Activate Python virtual environment
op install            # Install 'op' tool system-wide
```

### Building
```bash
op build              # Build openpilot (defaults to all cores)
scons -u -j$(nproc)   # Manual build with all cores
scons -u -j4          # Build with 4 cores
```

### Running & Testing
```bash
./launch_openpilot.sh # Main launch script
op start              # Start openpilot
op stop               # Stop openpilot
op restart            # Restart openpilot

op test               # Run all unit tests with pytest
op lint               # Run linter (ruff, mypy, codespell)
op post-commit        # Install linter as post-commit hook
```

### Development Tools
```bash
op juggle             # Run PlotJuggler (data visualization)
op replay             # Run Replay (drive replay system)
op cabana             # Run Cabana (CAN message viewer)
op sim                # Run openpilot in simulator
op clip               # Run clip tool (Linux only)
```

### Device Management
```bash
op adb                # Run adb shell
op ssh                # comma prime SSH helper
op esim               # Manage eSIM profiles
```

## Architecture Overview

### Process Architecture
- **Manager-based process orchestration** (`system/manager/`)
- Each component runs as a separate process (50+ processes defined in `process_config.py`)
- Process lifecycle managed by `manager.py`
- Processes can be Python or Native (C/C++) executables

### Messaging System
- **cereal** - Custom pub/sub messaging framework using Cap'n Proto + msgq
- Strong typing with schema definitions in `.capnp` files
- Supports both inter-process and intra-process communication
- Main schema: `cereal/log.capnp`

### Key Directories
```
cereal/              # Messaging system (Cap'n Proto + msgq)
common/              # Shared utilities
selfdrive/           # Core self-driving components
├── car/             # Car-specific interfaces (300+ implementations)
├── controls/        # Control algorithms (planner, radar, controlsd)
├── locationd/       # Localization and positioning
├── modeld/          # Neural network models for perception
├── monitoring/      # Driver monitoring system
└── ui/              # User interface components

sunnypilot/          # sunnypilot fork-specific extensions
├── mapd/            # Map data handling
├── modeld/          # Extended model implementations
├── mads/            # Modified driver assistance features
└── selfdrive/       # Extended selfdrive components

system/              # System-level services
├── manager/         # Process management and orchestration
├── hardware/        # Hardware abstraction layer (PC, TICI platforms)
├── camerad/         # Camera daemon
├── loggerd/         # Data logging system
└── athena/          # Cloud connectivity and updates

tools/               # Development and debugging tools
├── cabana/          # CAN message viewer/plotter
├── replay/          # Drive replay system
├── sim/             # Simulation environment
└── webcam/          # Webcam integration
```

### Hardware Abstraction
- **Hardware Abstraction Layer** (`system/hardware/`)
- Supports multiple platforms: PC, TICI (comma hardware)
- Abstract interfaces for cameras, sensors, GPS, etc.
- Platform-specific implementations in subdirectories

### Car Interface System
- **Car-specific implementations** (`selfdrive/car/`)
- Abstract car interface with brand/model-specific implementations
- **opendbc** - CAN database for different vehicle models (symlink to external repo)
- **panda** - Hardware interface for CAN bus communication

### Control System Pipeline
1. **camerad** → **modeld** (perception via neural networks)
2. **modeld** → **plannerd** (trajectory planning)
3. **plannerd** → **controlsd** (main control loop)
4. **controlsd** → **pandad** → **car** (CAN bus commands)

## Build System

**Primary build tool:** SCons (Python-based)
**Package manager:** uv (replacing pip)
**Configuration:** `pyproject.toml`

**Key build targets:**
- `scons -u` - Build everything
- `scons -c` - Clean build
- `scons -u debug=1` - Debug build

## Testing

**Test framework:** pytest with custom configuration in `pyproject.toml`
**Test paths:** Configured in `tool.pytest.ini_options.testpaths`
**C++ testing:** Catch2 framework
**Code quality:** ruff (linting), mypy (type checking), codespell (spelling)

**Run specific tests:**
```bash
pytest selfdrive/test/test_processes.py      # Run specific test file
pytest -k "test_controls"                    # Run tests matching pattern
pytest -m "not slow"                         # Skip slow tests
```

## Important File References

- **Main entry point:** `launch_openpilot.sh` → `launch_chffrplus.sh`
- **Process manager:** `system/manager/manager.py`
- **Process configuration:** `system/manager/process_config.py` (50+ processes)
- **Messaging schema:** `cereal/log.capnp`
- **Build configuration:** `pyproject.toml`
- **Development tools:** `tools/op.sh`
- **Car interface:** `selfdrive/car/card.py` (abstract base class)
- **Controls:** `selfdrive/controls/controlsd.py`
- **Model runner:** `selfdrive/modeld/modeld.py`

## Code Style & Conventions

**Python:**
- Line length: 160 characters
- Indentation: 2 spaces
- Use `ruff` for linting (configuration in `pyproject.toml`)
- Use `mypy` for type checking
- Banned imports: `selfdrive`, `common`, `system` (use `openpilot.` prefix)

**Import conventions:**
```python
# Correct:
from openpilot.selfdrive.car import car_helpers
from openpilot.common.params import Params

# Incorrect (banned):
from selfdrive.car import car_helpers
from common.params import Params
```

## Fork-Specific Notes (sunnypilot)

**Key extensions:**
- `sunnypilot/` directory contains fork-specific features
- Extended model implementations in `sunnypilot/modeld/`
- Map data handling in `sunnypilot/mapd/`
- Modified driver assistance features in `sunnypilot/mads/`

**Cloud services:**
- Custom Athena host: `ws://athena.mr-one.cn`
- Custom API host: `http://res.mr-one.cn`
- sunnylink: sunnypilot-specific cloud features

## Development Workflow

1. **Setup:** `op setup` (installs dependencies, creates virtual environment)
2. **Build:** `op build` or `scons -u -j$(nproc)`
3. **Test:** `op test` (runs pytest with configured test paths)
4. **Lint:** `op lint` (ruff, mypy, codespell)
5. **Run:** `./launch_openpilot.sh` or `op start`
6. **Debug:** Use tools like cabana, replay, or sim

## Notes for Claude Code

- This is a **large, complex system** with 50+ processes running concurrently
- **Inter-process communication** uses the cereal messaging system
- **Hardware abstraction** is critical - code should work on PC and embedded devices
- **Car-specific implementations** are extensive (300+ models)
- **Safety-critical code** - changes to controls, planning, or car interfaces require careful testing
- **Fork-specific features** are in the `sunnypilot/` directory
- Use `tools/op.sh` for common operations rather than manual commands
- Always check `pyproject.toml` for project configuration and dependencies