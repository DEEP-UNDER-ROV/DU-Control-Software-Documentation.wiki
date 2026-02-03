This page describes how to install and set up DU-Control, a ROS 2–based software package for 
controlling and simulating an ROV (Remotely Operated Vehicle) using MAVROS. 

The software is developed and tested using ROS 2 Jazzy Jalisco on Ubuntu Linux. 

***

# Supported Platform

DU Control is intended to run on the following platform: 

**Operating System** : Ubuntu 24.04 LTS 

**ROS Version**      : ROS 2 Jazzy Jalisco 

**Architecture**     : x86_64 

**Target Vehicle**   : ROV using ArduSub (via MAVROS) 

Other Linux distributions or ROS versions may work but are not officially tested.

# Prerequisites
## 1. Operating System  
Recommended dependencies: Ubuntu 24.04 LTS 
verify using,

`lsb_release -a `

## 2. ROS 2 Jazzy Jalisco 
Install ROS 2 Jazzy Jalisco by the following official ROS documentation, 
https://docs.ros.org/en/jazzy/Installation.html 
After installation, verify that ROS is correctly installed and the environment is sourced, 

`ros2 –version 
source /opt/ros/jazzy/setup.bash `

## 3. Python Dependencies 
DU Control nodes are written in Python. The following Python packages are required,

`sudo apt install -y python2-pip 
pip3 install numpy `

## 4. MAVROS (ROS 2) 
DU Control communicates with ArduSub through MAVROS. 
Install MAVROS for ROS 2 Jazzy,

`sudo apt install -y ros-jazzy-mavros ros-jazzy-mavros-extras `

Install GeographicLib datasets (required for MAVROS)

`sudo geographiclib-get-geoids egm96-5`

Verify MAVROS installation 

`ros2 pkg list | grep mavros `

## 5. Gazebo 
Install Gazebo using the official package manager:

`sudo apt update 
sudo apt install gazebo`

Alternatively, if using Gazebo Sim (Ignition / GZ):

`sudo apt install gz-garden`

The version of Gazebo should be compatible with the installed ROS 2 Jazzy distribution. 
ArduPilot Gazebo Plugin 
DU Control relies on the ArduPilot Gazebo plugin to simulate the BlueROV2 underwater vehicle. 
Clone and build the plugin:

`git clone https://github.com/ArduPilot/ardupilot_gazebo.git 
cd ardupilot_gazebo 
mkdir build && cd build 
cmake .. 
make 
`

Environment Setup 
Set the required Gazebo environment variables so that Gazebo can locate the vehicle models and 
plugins:

`export 
GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:${GZ_SIM
_SYSTEM_PLUGIN_PATH} 
export 
GZ_SIM_RESOURCE_PATH=$HOME/ardupilot_gazebo/models:$HOME/ardupi
lot_gazebo/worlds:${GZ_SIM_RESOURCE_PATH}`

To make these changes persistent, add the commands to ~/.bashrc. 
Verifying Installation 
To verify that Gazebo is correctly installed and configured, run:

`gz sim bluerov2_underwater.sdf`

If the underwater world and BlueROV2 model load successfully, the Gazebo installation is 
complete.

## 6. Vehicle / Simulator 
At least one of the following options is required: 

• Real ROV 
ArduSub firmware is already installed with MAVLink connection (USB / UDP) 

• Simulation 
ArduSub SITL and Gazebo