# Ahmed Abdelkader

**Robotics Engineer · ROS 2 and industrial automation**

I work where hardware meets software. I build and test robot navigation, manipulation, and perception systems, and work with the PLCs and sensors behind industrial automation. Open to robotics roles anywhere in Germany.

[Portfolio](https://ahmedabdelkader.de/) · [LinkedIn](https://www.linkedin.com/in/ahmed-abdelkader-111b0a233/)

## Industry experience

**RESOL · Working Student, Automation and Laboratory R&D**

![Illustration of a fictional flow test bench with sensors, a control cabinet, and an operator screen](media/flow-test-bench.webp)

*Illustration of a fictional laboratory setup.*

- **PLC and HMI:** Develop Structured Text logic and operator controls for manual and automatic operation. Trace the response from flow setpoint to valve command and measured flow.
- **Sensors:** Integrate IO-Link reference sensors, map and scale process data, and troubleshoot communication and measurement issues.
- **Process data:** Read PLC values via OPC UA and compare sensor, PLC, and dashboard readings.
- **Fault detection:** Simulate noisy, frozen, and drifting readings. Prepare labelled data and train a random forest in Python.

At KERFA, I supported PLC logic, drive setup, and technical documentation.

[RESOL experience](https://ahmedabdelkader.de/#resol) · [Interactive sensor-fault example](https://ahmedabdelkader.de/#sensor-demo)

## Selected projects

### TurtleBot3 Lab Navigation

I ran a four-waypoint task on a physical TurtleBot3 Waffle Pi using Nav2 and a Cartographer map. The original lab experiment completed **6 of 7 missions** and reached **24 of 25 waypoints**. The published C++ node is a reimplementation. It passes a ROS 2 Humble build and a mock Nav2 test. Hardware validation of that node is pending.

<a href="https://ahmedabdelkader.de/project.html?id=turtlebot3-navigation"><img src="media/turtlebot3.gif" width="540" alt="TurtleBot3 Waffle Pi driving around obstacles in the lab"></a>

[Source and setup](https://github.com/ahmed88ii/turtlebot3-lab-navigation) · [Lab results and videos](https://ahmedabdelkader.de/project.html?id=turtlebot3-navigation) · [CI checks](https://github.com/ahmed88ii/turtlebot3-lab-navigation/actions/workflows/ros-check.yml)

| Project | What I built or tested |
| --- | --- |
| [TurtleBot3 Pick and Place](https://github.com/ahmed88ii/turtlebot3-pick-and-place) | Simulated three-table cube transfer with MoveIt 2, Gazebo and an OpenMANIPULATOR-X arm. |
| [LiDAR Object Detection](https://ahmedabdelkader.de/project.html?id=lidar-object-detection) | Three-person project using MATLAB YOLOv4 on bird's-eye-view Livox images. Thesis AP was **0.496** for cars and **0.250** for pedestrians. |
| [Text-Guided Grasping with Kinova](https://ahmedabdelkader.de/project.html?id=kinova-text-guided-grasping) | Hand-eye calibration and text-guided box detection. Grasp planning in MoveIt 2 is in progress. |

## Engineering tools

- **Robotics:** ROS 2, Nav2, MoveIt 2, Gazebo, RViz, LiDAR
- **Industrial automation:** PLCnext, HMI, Structured Text, IO-Link, OPC UA
- **Programming and data:** C++, Python, MATLAB, Git, Grafana
