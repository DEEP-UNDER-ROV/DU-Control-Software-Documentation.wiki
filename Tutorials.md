This tutorial explains how to build, launch, and run the DU Control ROV software stack using 
ROS 2 Jazzy, ArduSub SITL, Gazebo, and MAVROS.Follow the steps in order, as each component 
depends on the previous one. 

The demo video can be accessed by the following link: 

https://drive.google.com/drive/folders/1hnxCfHxfAUy_c1r6-Ci3Viy--aWPLErV

Overview of the System Startup Flow 
The system consists of several independent processes that must be launched separately: 

1. Gazebo simulator (environment & vehicle model) 

2. ArduSub Software-In-The-Loop (SITL) 

3. MAVROS (ROS ↔ ArduPilot bridge) 

4. Image bridge (Gazebo ↔ ROS) 

5. Perception node 

6. Mission / autonomy node 

Each component typically runs in a separate terminal.

## 1. Verify MAVROS Pose Output (Optional Check) 
Before running the full system, you can verify whether MAVROS is already publishing pose data: 

`ros2 topic echo /mavros/local_position/pose`

If MAVROS is not running yet, this command will wait until the topic becomes available.

## 2. Build and Source the ROS 2 Workspace 
Make sure all ROS 2 packages are built and sourced.

`cd ~/rov_control_ws 
colcon build --symlink-install 
source install/setup.bash`

This step builds all custom ROV control packages and makes ROS 2 nodes executable from the 
terminal.

## 3. Enable Multicast Networking (Required) 
Gazebo and MAVLink communication require multicast support:

`sudo ip route add 224.0.0.0/4 dev lo`

This ensures proper internal UDP communication on the local machine.

## 4. Clean Previous Simulation Processes 
Before starting a new simulation, terminate any leftover processes:

`pkill -9 -f gz && \ 
pkill -9 -f sim_vehicle && \ 
pkill -9 -f arducopter && \ 
pkill -9 -f mavproxy && \ 
pkill -9 -f python3 && \ 
pkill -9 -f ruby `

This prevents port conflicts and duplicated MAVLink streams.

## 5. Launch Gazebo Simulator 
Set Gazebo resource paths in the first terminal: 

`export 
GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:${GZ_SI
M_SYSTEM_PLUGIN_PATH} 
export 
GZ_SIM_RESOURCE_PATH=$HOME/ardupilot_gazebo/models:$HOME/ardup
ilot_gazebo/worlds:${GZ_SIM_RESOURCE_PATH} `

Launch the underwater simulation environment:

`gz sim -v4 -r bluerov2_underwater.sdf`

This starts Gazebo physics engine, BlueROV2 underwater model, and sensors.

## 6. Start ArduSub SITL
Open a second terminal, then navigate to the ArduSub directory:

`cd ~/ardupilot/Ardusub`

Launch the SITL simulation 

`gz sim -v4 -r bluerov2_underwater.sdf `

This runs ArduSub autopilot firmware, MAVLink output in JSON mode, and a simulated 
underwater vehicle 
Inside the ArduSub console:

`param set ARMING_CHECK 0 
param set DISARM_DELAY 0 
output add 127.0.0.1:14540 `

These commands will disable arming safety checks, remove disarm delay, and forward MAVLink 
data to UDP port 14540 

## 7. Launch MAVROS 
Open another terminal, then start MAVROS and connect it to ArduSub: 

`ros2 run mavros mavros_node --ros-args -p 
fcu_url:=udp://:14540@`

MAVROS acts as a bridge between ArduSub (MAVLink) and ROS 2 topics and service. At this 
point, topics should become available. 

## 8. Start Image Bridge 
Bridge Gazebo camera images into ROS 2 with the fourth terminal:

`ros2 run ros_gz_image image_bridge /camera/image_raw `

This enables ROS-based perception nodes to receive camera data.

## 9. Run the Perception Node 
Open the fifth terminal, then source the workspace again (for new terminals):

`cd ~/rov_control_ws 
source install/setup.bash`

Run the perception module:

`ros2 run rov_autonomy_pkg perception_node`

This node subscribes to camera topics, processes visual data, and publish perception results for 
autonomy logic.

## 10. Start the Mission Controller 
In the sixth terminal launch the autonomous mission node: 

`cd ~/rov_control_ws 
source install/setup.bash 
ros2 run rov_autonomy_pkg sar_node`

This node will arm the vehicle, switches to GUIDED mode, and executes the autonomous SAR 
mission


***

# TL;DR

```# 1. Create Workspace
mkdir -p ~/rov_control_ws/src
cd ~/rov_control_ws/src

# 2. Clone Repository
git clone [https://github.com/YOUR_USERNAME/rov_autonomy_pkg.git](https://github.com/YOUR_USERNAME/rov_autonomy_pkg.git)

# 3. Install Dependencies
cd ~/rov_control_ws
rosdep install --from-paths src --ignore-src -r -y
pip install opencv-python numpy

# 4. Build
colcon build --symlink-install
source install/setup.bash

# 5. Spawn Gazebo
pkill -9 -f gz && pkill -9 -f sim_vehicle && pkill -9 -f arducopter && pkill -9 -f mavproxy && pkill -9 -f python3 && pkill -9 -f ruby
#Spawn Gazebo
# Set Path (Wajib)
export GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:${GZ_SIM_SYSTEM_PLUGIN_PATH}
export GZ_SIM_RESOURCE_PATH=$HOME/ardupilot_gazebo/models:$HOME/ardupilot_gazebo/worlds:${GZ_SIM_RESOURCE_PATH}
# Jalankan Gazebo
gz sim -v4 -r bluerov2_underwater.sdf

# 6. Run SITL
cd ~/ardupilot/ArduSub
# Gunakan mode JSON
sim_vehicle.py -v ArduSub -f JSON -L RATBeach --console

# 7. Run SITL Commands
param set ARMING_CHECK 0
param set DISARM_DELAY 0
output add 127.0.0.1:14540

# 8. Run MAVROS
# Mode Listening di port 14540
ros2 run mavros mavros_node --ros-args -p fcu_url:=udp://:14540@

# 9. Run Image Bridge (Image from GZ to ROS)
ros2 run ros_gz_image image_bridge /camera/image_raw

# 10. Perception Node and Open Camera
cd ~/rov_control_ws && source install/setup.bash
ros2 run rov_autonomy_pkg perception_node

# 11. Run Mission
cd ~/rov_control_ws && source install/setup.bash
ros2 run rov_autonomy_pkg sar_node
```