This software package, DU Control, is built upon and integrates multiple open-source frameworks, 
libraries, and tools developed by the robotics and open-source communities. The authors would 
like to acknowledge and thank the contributors of the following projects, without which this work 
would not have been possible.

| Approach / Tool | License | Usage | Web / Repository | Description |
|-----------------|---------|-------|------------------|-------------|
| **ROS 2** | Apache License 2.0 | All control, mission, and perception nodes are implemented as ROS 2 nodes. | https://www.ros.org/ | ROS 2 is a flexible and extensible middleware framework for building distributed robotic systems. It provides communication primitives such as nodes, topics, services, and parameters used extensively throughout this project. |
| **MAVROS** | BSD 3-Clause License | Used to interface ROS 2 controllers with ArduPilot (ArduSub), enabling vehicle state monitoring, velocity control, arming, and mode switching. | https://github.com/mavlink/mavros | MAVROS is a ROS package that provides a communication bridge between MAVLink-based autopilots and ROS. |
| **ArduPilot / ArduSub** | GNU General Public License v3 (GPLv3) | Provides low-level control, state estimation, and vehicle dynamics during simulation (SITL). | https://ardupilot.org/ | ArduPilot is an open-source autopilot system supporting multiple vehicle types. ArduSub is the underwater vehicle (ROV/AUV) variant of ArduPilot. |
| **Gazebo** | Apache License 2.0 | Used to simulate the underwater environment and the BlueROV2 model during Software-In-The-Loop (SITL) testing. | https://gazebosim.org/ | Gazebo is a robotics simulation environment capable of simulating physics, sensors, and vehicles in complex environments. |
| **ArduPilot Gazebo Plugin** | GNU General Public License v3 (GPLv3) | Allows Gazebo-simulated ROV dynamics to communicate with ArduSub through MAVLink. | https://github.com/ArduPilot/ardupilot_gazebo | A Gazebo plugin that enables tight integration between Gazebo and ArduPilot SITL. |
| **OpenCV** | Apache License 2.0 | Utilized in the perception node for image acquisition and visual processing. | https://opencv.org/ | OpenCV is an open-source computer vision library providing tools for image processing and vision-based algorithms. |
| **NumPy** | BSD License | Used for mathematical operations and data handling in control and mission logic. | https://numpy.org/ | NumPy is a fundamental package for scientific computing in Python, offering efficient numerical operations. |
| **ros_gz_image** | Apache License 2.0 | Used to bridge camera images from the Gazebo simulator into ROS 2 topics. | https://github.com/gazebosim/ros_gz | A ROS–Gazebo bridge package for streaming image data between Gazebo Sim and ROS 2. |
| **Python** | Python Software Foundation License | All control, mission, and perception logic is implemented in Python. | https://www.python.org/ | Python is a high-level programming language widely used in robotics for rapid development and prototyping. |

This project also benefits from: 
• The ROS and ROS 2 community 
• The MAVLink and ArduPilot developer communities 
• Open-source contributors providing examples, tutorials, and tools 
Their continuous contributions help advance robotics research and education.