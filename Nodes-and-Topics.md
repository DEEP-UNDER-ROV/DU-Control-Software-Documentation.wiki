This section lists all ROS 2 topics and services used by the four control nodes in the DU Control 
package. All nodes rely on MAVROS to communicate with the ROV autopilot.

| Topic / Service | Type | Direction (from ROS Node) | Description |
|-----------------|------|---------------------------|-------------|
| `/mavros/state` | `State` | Sub | Current state of the ROV |
| `/mavros/local_position/pose` | `PoseStamped` | Sub | Current position and orientation |
| `/mavros/setpoint_velocity/cmd_vel_unstamped` | `Twist` | Pub | Velocity command to control ROV (linear and angular) |
| `/mavros/set_mode` | `SetMode` | Client | Request to change flight mode (e.g. GUIDED) |
| `/mavros/cmd/arming` | `CommandBool` | Client | Request to activate ROV (arming) |


In DU Control, the control system is implemented as four independent ROS 2 nodes, where each 
node represents a different control level and mission complexity. All nodes communicate with the 
vehicle through MAVROS and follow an event-driven architecture. 

<img width="558" height="519" alt="Screenshot 2026-02-03 235129" src="https://github.com/user-attachments/assets/125b66f7-c9f4-4d47-91b9-02a48fc60766" />

## simple_controller

The simple_controller node provides the most basic form of autonomous control for the ROV. It 
is responsible for sending constant or pre-defined velocity commands to the vehicle after ensuring 
that the ROV is connected, armed, and operating in the correct control mode for depth hold (z 
direction). This node subscribes to vehicle state and pose information but does not perform 
advanced decision-making or feedback control. Its primary purpose is to serve as a minimal 
working controller for system testing, actuator validation, and early-stage integration with 
MAVROS. 

## heading_controller

The heading_controller node extends the functionality of the simple controller by introducing 
heading (yaw) control. In addition to monitoring the vehicle state and position, this node computes 
the current yaw angle from the orientation data and applies feedback control to maintain or reach 
a desired heading. The output remains velocity-based, but angular velocity commands are now 
actively regulated. This node is typically used when directional stability is required, such as during 
straight-line motion or station keeping.

## waypoint_controller

The waypoint_controller node enables position-based navigation by guiding the ROV through a 
sequence of predefined waypoints. It continuously evaluates the vehicle’s current position relative 
to the active waypoint and generates velocity commands to minimize the positional error. 
Waypoint transitions are handled internally once the vehicle reaches an acceptable proximity 
threshold. This node represents a mid-level autonomy controller, bridging low-level velocity 
control and higher-level mission planning. 

## sar_mission

The sar_mission_controller node implements mission-level autonomy using a finite state machine 
(FSM). Instead of directly focusing on control laws, this node coordinates different phases of a 
Search and Rescue (SAR) mission, such as initialization, navigation, and mission completion. 
Control outputs are still published as velocity commands through MAVROS, but the decision of 
what motion to perform is driven by the current mission state. This node demonstrates how higher
level logic can be layered on top of the same control and communication framework used by the 
other controllers.
