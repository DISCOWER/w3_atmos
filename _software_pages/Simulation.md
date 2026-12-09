---
title: Simulation
author: Pedro Roque
date: 2025-02-04
layout: software-page
order_no: 2
---
This guide outlines the steps to run Software-In-The-Loop (SITL) simulation with ATMOS and PX4 Autopilot.

Want to quickly try out ATMOS with MPC? Check out [Test ATMOS in Docker](#test-atmos-in-docker) at the bottom of this page.

## Running the Simulator

Before starting, ensure PX4 Autopilot is set up on your local machine as outlined in [PX4 Autopilot section]({{ site.url }}/software_pages/PX4/#px4-autopilot). It is also useful to have QGroundControl, outlined in [Setting up QGroundControl]({{ site.url }}/software_pages/PX4/#setting-up-qgroundcontrol).

The FreeFlyers with PX4 controller can be simulated using Gazebo. Gazebo should have been installed when setting up required packages for `PX4-Autopilot`. If not, installation instructions for Gazebo can be found [here](https://gazebosim.org/docs/harmonic/install_ubuntu/).

With Gazebo installed, navigate to your local PX4 Autopilot directory and build PX4 SITL configured for *spacecraft*:

```bash
make px4_sitl_spacecraft
```

Run the simulation from the PX4 directory:

```bash
PX4_UXRCE_DDS_NS=<namespace> make px4_sitl_spacecraft gz_atmos
```

*PX4_UXRCE_DDS_NS* can be skipped if no namespace is needed.

To launch with a specific Gazebo world, e.g., `kthspacelab` (KTH Space Robotics Laboratory), append it to the launch argument:

```bash
PX4_UXRCE_DDS_NS=<namespace> make px4_sitl_spacecraft gz_atmos_kthspacelab
```

**PX4_Launch**

To make the process of setting up and launching the simulation easier, we recommend our [PX4 SITL launcher](https://github.com/DISCOWER/px4_launch). Clone it and set `PX4_Autopilot_Dir` to your PX4 Autopilot directory:

```bash
git clone https://github.com/DISCOWER/px4_launch.git
export PX4_Autopilot_Dir=<Your PX4-Autopilot Path>
```

Configure `launch_px4_sitl.py`, then run the simulation:

```bash
cd px4_launch
./launch_px4_sitl.py
```

The launcher also supports launching multiple PX4 SITL vehicles in a single simulation instance.

## Running Micro-XRCE-DDS-Agent Locally

PX4 uses Micro-XRCE-DDS as middleware to allow its uORB messages to be published and subscribed to on a companion computer as though they were ROS 2 topics. Although the Micro-XRCE-DDS-Agent is preconfigured on the Jetson, we recommend installing it locally as well for simulation, testing, and development.

Install Micro-XRCE-DDS-Agent from snap-store:

```bash
sudo snap install micro-xrce-dds-agent --edge
```

Once installed, connect the Micro-XRCE-DDS-Agent to the PX4-SITL:

```bash
micro-xrce-dds-agent udp4 -p 8888
```

## Subscribe to topics

Similarly to the hardware version, you should now see the topics being published in ROS 2:
```bash
ros2 topic list
```

Same as for the Onboard Computer Setup, your computer needs to build and source `px4_msgs` to subscribe and publish to PX4's ROS 2 messages:
```bash
mkdir -p ~/px4_ws/src
cd ~/px4_ws/src
git clone git@github.com:DISCOWER/px4_msgs.git
cd ~/px4_ws
colcon build
source install/setup.bash
```

Source the workspace in each terminal where you use `px4_msgs`. To do this automatically in new terminals, add `source ~/px4_ws/install/setup.bash` to your `~/.bashrc`.

Test it:
```bash
ros2 topic echo /<ns>/fmu/out/vehicle_odometry
```

The hardware is now being mimicked in software!

## Try Control

In the [PX4-MPC](https://github.com/DISCOWER/px4-mpc) repository, we provide a few nonlinear model predictive controller examples for the spacecraft model. We encourage you to follow the steps there provided and try controlling ATMOS!

<img src="/assets/images/px4_mpc_sample.gif"
     alt="ATMOS moving between setpoint poses in Gazebo with PX4-MPC"
     width="720"
     style="display: block; margin: 0 auto;">

## Test ATMOS in Docker

Prebuilt Docker images let you run the ATMOS simulation and an example MPC controller without installing Gazebo, QGroundControl, or ROS 2. The simulation image starts Gazebo with a default ATMOS in the KTH Space Robotics Laboratory and launches QGroundControl; the controller image runs [PX4-MPC](https://github.com/DISCOWER/px4-mpc) for an ATMOS with namespace `pop` in `direct allocation` mode.

### Start the simulation

Pull the simulation image:

```bash
docker pull constellation.discower.io/common/kth-spacelab-sim:latest
```

Launch the simulator with access to your display. Keep this terminal running:

```bash
docker run --rm -it \
            --network host \
            --ipc host \
            -e DISPLAY="$DISPLAY" \
            -e XAUTHORITY=/tmp/.Xauthority \
            -v "$XAUTHORITY":/tmp/.Xauthority:ro \
            -v /tmp/.X11-unix:/tmp/.X11-unix \
            --device /dev/dri \
            constellation.discower.io/common/kth-spacelab-sim:latest \
            pop
```

The last argument is the namespace of the ATMOS free-flyer to spawn, here `pop`. To spawn several free-flyers, give one namespace for each, e.g., `snap crackle pop`. Gazebo opens with the ATMOS on the lab floor, and QGroundControl shows it in **Manual** mode.

### Run the MPC controller

In a second terminal, pull and run the controller image. It controls an ATMOS with namespace `pop`:

```bash
docker pull constellation.discower.io/common/px4-mpc:latest
docker run --rm -it --network host --ipc host constellation.discower.io/common/px4-mpc:latest
```

Once the controller is publishing setpoints, switch to Offboard and arm in QGroundControl: click **Manual** in the top bar and select **Offboard**, then click **Ready To Fly** and **Arm**. ATMOS now moves between predefined setpoint poses in Gazebo.

Because both containers use the host network, the simulated topics are also available on your computer. With `px4_msgs` built and sourced as in [Subscribe to topics](#subscribe-to-topics), you can echo them:

```bash
ros2 topic echo /pop/fmu/out/vehicle_odometry
```

To stop, disarm the robot in QGroundControl and close QGroundControl, then press Ctrl+C in both terminals.
