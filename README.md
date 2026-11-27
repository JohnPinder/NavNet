# NavNet

Collaborative platform for developing, simulating, and testing SWARM drone systems.

> **Safety notice:** This project is for controlled research and compliant outdoor or indoor test environments. Always follow local aviation regulations, obtain required permissions, maintain visual line of sight, and establish a tested failsafe process.

## Overview

NavNet provides a shared foundation for multi-drone development, including:

- Coordinated flight behavior
- Real-time telemetry
- Inter-drone communication
- Formation control
- Mission planning
- Hardware-in-the-loop and software-in-the-loop simulation
- Distributed localization and navigation
- Experimental AI and autonomy research

## Key Features

- Swarm formation and rendezvous
- Waypoint and geofence management
- Leader-follower and decentralized control modes
- Peer-to-peer and relay-capable networking
- Fleet health monitoring
- Fail-safe and emergency landing behavior
- ROS-compatible architecture
- Reproducible simulation environments
- Modular vehicle and sensor integrations

## Recommended Architecture

```text
┌──────────────┐       ┌──────────────┐
│ Ground Control│◄─────►│ Mission Server│
└──────┬───────┘       └──────┬───────┘
       │                      │
       └──────────┬───────────┘
                  ▼
           Communication Hub
          ┌───────┼───────┐
          ▼       ▼       ▼
       Drone A Drone B Drone C
          │       │       │
          └── Sensors / Flight Controllers ──┘
```

Each drone should separate high-level autonomy from safety-critical flight control.

## Getting Started

### Prerequisites

- Git
- Docker and Docker Compose
- Python 3.10+
- ROS 2 (recommended: Jazzy or Humble)
- A simulator such as Gazebo or AirSim
- Compatible drone firmware, such as PX4 or ArduPilot

### Clone the Repository

```bash
git clone https://github.com/JohnPinder/NavNet.git
cd NavNet
```

### Environment Setup

```bash
cp .env.example .env
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run a Simulation

```bash
docker compose up -d
ros2 launch navnet_bringup swarm_sim.launch.py
```

To open the mission interface:

```text
http://localhost:8080
```

## Repository Structure

```text
NavNet/
├── docs/                  # Documentation and protocol specifications
├── src/
│   ├── navnet_core/       # Shared swarm logic
│   ├── navnet_missions/   # Mission planners and behaviors
│   ├── navnet_perception/ # Detection and localization
│   ├── navnet_comms/      # Networking and message transport
│   └── navnet_control/    # Formation and flight control
├── simulation/            # Gazebo, SITL, and HIL configurations
├── hardware/              # Vehicle, radio, and sensor configurations
├── tools/                 # Development and deployment utilities
├── tests/                 # Unit, integration, and safety tests
├── docker-compose.yml
└── CONTRIBUTING.md
```

## Development Workflow

1. Create a feature branch:

```bash
git switch -c feature/<short-description>
```

2. Implement and document changes.
3. Add unit and simulation tests.
4. Run quality checks:

```bash
pre-commit run --all-files
pytest
colcon test
```

5. Open a pull request with:
   - The problem being solved
   - Design decisions
   - Testing evidence
   - Safety implications
   - Reproduction or demonstration instructions

## Swarm Safety Requirements

Every flight-ready contribution must include:

- Geofence enforcement
- Battery and link-loss handling
- Controlled return-to-launch behavior
- Independent emergency stop
- Position and altitude limits
- Multi-drone collision avoidance
- Pre-flight health checks
- Simulation validation before physical testing
- Logged telemetry and reproducible mission data

## Contributing

Contributions are welcome from robotics, control, networking, AI, and hardware developers.

Please follow these principles:

- Prefer small, focused pull requests
- Keep interfaces backward compatible
- Add tests for new autonomy behaviors
- Treat degraded communications as a normal operating condition
- Do not merge safety-critical changes without independent review
- Avoid committing API keys, credentials, or flight logs containing sensitive data

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Testing

```bash
pytest tests/unit
pytest tests/integration
docker compose --profile simulation up
colcon test --event-handlers console_direct+
```

## Security

Report security issues privately to the maintainers instead of publishing them in public issues. Include affected components, reproduction steps, and potential impact.

## Licensing

Add a license file and update this section once the project license has been selected.

## Resources

- [PX4 Autopilot](https://px4.io/)
- [ArduPilot](https://ardupilot.org/)
- [ROS 2](https://docs.ros.org/)
- [Gazebo](https://gazebosim.org/)
- [Open Robotics](https://www.openrobotics.org/)
