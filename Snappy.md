# Snappy: Software Architecture

## High-level Architecture

Everything on this page runs on the Jetson under ROS 2 Humble, inside Docker. The boards (ESCs, power, BMS) have their own firmware and are covered in [[Hardware]].

```mermaid
flowchart TD
    Drivers["Sensors and drivers"] --> StateEst["State estimation"]
    Cameras["Cameras"] --> Vision["Computer Vision"]
    StateEst --> Controls["Controls"]
    StateEst --> Planner["Mission planner"]
    Vision --> Planner
    Planner --> Controls
    Controls --> Allocator["Thruster allocator"]
    Allocator --> CanDriver["CAN driver node"]
    CanDriver --> ESC["ESC boards"]
    Safety["Safety"] --> Controls
    Safety --> CanDriver
    Kill["Kill switch (hardwired)"] --> ESC
```

| Subsystem | Package | What we use |
|---|---|---|
| Sensors and drivers | `snappy_drivers` | One ROS node per device |
| State estimation | `snappy_estimation` | Error-state Kalman filter (ESKF) |
| Controls | `snappy_control` | Cascaded PID + thruster allocator |
| Mission planner | `snappy_autonomy` | BehaviorTree.CPP |
| Vision | `snappy_computer_vision` | Object detection on two RealSense cameras |
| Safety | `snappy_safety` | Arm state, timeouts, pre-dive checks |
| Simulation | separate repo | Stonefish |
| Shared messages | `snappy_interfaces` | Custom messages, services, actions |


# Topic/Data Flow
# Interfaces
