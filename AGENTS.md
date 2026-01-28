# LeFranX Project Guidelines for AI Agents

## Project Overview
LeFranX is an extension for the [LeRobot](https://github.com/huggingface/lerobot) framework, adding support for the Franka Emika FER robot and the XHand robot. It is an instantiation of the LeVR framework.

## Repository Structure
- `franka_server/`: C++ server for real-time control of the Franka robot.
- `franka_xhand_teleoperator/`: Python/C++ bridge for teleoperation.
- `vr-dex-retargeting/`: Hand pose retargeting logic (based on dex-retargeting).
- `src/lerobot/`: Extension classes (Robots, Teleoperators) to be merged with LeRobot.
- `scripts/`: Deployment and training scripts.

## Build, Lint, and Test Commands

### 1. Franka Server (C++)
- **Build**: 
  ```bash
  cd franka_server
  bash build.sh
  ```
- **Run**:
  ```bash
  ./build/franka_server [ROBOT_IP]
  ```

### 2. Python Components
- **Install (Editable)**:
  ```bash
  # In franka_xhand_teleoperator/
  pip install -e .
  
  # In vr-dex-retargeting/
  pip install -e .
  ```
- **Linting/Formatting**:
  ```bash
  ruff check .
  ruff format .
  ```
- **Testing**:
  ```bash
  # Run all tests
  pytest
  
  # Run a single test file
  pytest tests/test_optimizer.py
  
  # Run a specific test function
  pytest tests/test_optimizer.py::test_optimization_convergence
  ```

## Code Style Guidelines

### Python
- **Naming Conventions**:
  - Classes: `PascalCase` (e.g., `FrankaFER`, `XHandConfig`)
  - Functions/Methods: `snake_case` (e.g., `get_observation`, `send_action`)
  - Variables/Attributes: `snake_case` (e.g., `server_ip`, `_is_connected`)
  - Constants: `UPPER_CASE` (e.g., `CONTROL_CYCLE_TIME`)
- **Imports**:
  - Prefer absolute imports for external packages and `lerobot` (e.g., `from lerobot.cameras.utils import ...`).
  - Use relative imports for internal module structure (e.g., `from ..robot import Robot`).
  - Standard library -> Third-party -> Local imports.
- **Types**:
  - Mandatory type hints for function signatures.
  - Use `typing` module or built-in generics (Python 3.9+).
  - Use `numpy.ndarray` for multi-dimensional data.
- **Formatting**:
  - Follow PEP 8 (enforced by `ruff`).
  - Line length: 88 characters.
- **Error Handling**:
  - Use specific exceptions (e.g., `ValueError`, `ConnectionError`).
  - Use custom `lerobot.errors` where applicable (e.g., `DeviceNotConnectedError`).
  - Log errors using `logging.getLogger(__name__).error()`.

### C++
- **Naming Conventions**:
  - Classes: `PascalCase` (e.g., `FrankaPositionServer`)
  - Methods/Functions: `camelCase` (e.g., `setupNetworking`)
  - Variables: `camelCase` (e.g., `clientSocket`)
  - Private Members: Trailing underscore (e.g., `running_`, `positionMutex_`)
  - Constants: `UPPER_CASE` (e.g., `PORT`, `COMMAND_TIMEOUT_SEC`)
- **Memory Management**:
  - Prefer smart pointers (`std::unique_ptr`, `std::shared_ptr`) over raw pointers.
- **Error Handling**:
  - Use exceptions for initialization and critical failures (`std::runtime_error`).
  - Print errors to `std::cerr` for non-halting issues in the control loop.

## Architecture Specifics
- **Communication**: Python classes (`FrankaFER`) communicate with the C++ server via TCP sockets using a text-based protocol (e.g., `GET_STATE`, `SET_POSITION`).
- **Safety**: 
  - The C++ server uses `ruckig` for trajectory smoothing.
  - Python code should use `ensure_safe_goal_position` to clip targets.
- **Robots**: New robots should inherit from `lerobot.robots.utils.Robot` and implement `connect`, `get_observation`, `send_action`, and `disconnect`.

## Note on External Rules
No project-specific `.cursorrules` or `.github/copilot-instructions.md` were found. Follow the above guidelines strictly.
