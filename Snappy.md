# Snappy: Software Architecture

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

# Topic/Data Flow
# Interfaces
