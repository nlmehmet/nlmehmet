# Mehmet Onal

I study Robotics and Artificial Intelligence at Bursa Uludağ University in Türkiye. I build robot simulations in ROS 2 and Gazebo, then use sensor logs to check how closely the robots follow their commands.

**Open to internships in robotics, embedded software and applied AI.**

[Engineering portfolio](https://nlmehmet.github.io/) · [All repositories](https://github.com/nlmehmet?tab=repositories) · [Türkçe](#türkçe)

[Robot arm](#six-axis-robot-arm) · [AEROLAB](#aerolab) · [Humanoid](#humanoid-locomotion) · [Controls](#control-systems) · [Machine learning](#applied-machine-learning)

## Robotics

### Six-axis robot arm

**ROS 2 Humble · Gazebo Fortress · ros2_control · STM32**

I built a hardware-free demo that turns the base, moves all six joints and returns the arm to zero in eight seconds of simulation time. The [automated test](https://github.com/nlmehmet/ros2-robot-arm/actions/runs/49166679201) opened the Gazebo window and the trajectory controller reported `SUCCEEDED`.

| Arm model in RViz | Gazebo Fortress test session |
| --- | --- |
| [![Six-axis arm model in RViz](https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/932a574bdc82758e7ced904b106f06271e31cd51/docs/media/rviz-reference.png)](https://github.com/nlmehmet/ros2-robot-arm) | [![Gazebo window with reference_arm in the entity tree](media/gazebo-view.png)](media/gazebo-view.png) |

**[Run the demo](https://github.com/nlmehmet/ros2-robot-arm/blob/d1c084528e62325de1b73fab0f3fc08b9404b2d4/docs/quickstart.md#gazebo-window)** · [View the code](https://github.com/nlmehmet/ros2-robot-arm/tree/feature/gazebo-view) · [Watch joint feedback](https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/83a9b1ed2b408ff23b5e14008d2b51ef307a0861/docs/media/stm32-joint-feedback.gif)

For the graphical demo, check out `feature/gazebo-view` before building. An optional STM32 joystick controls the simulated joints. In a [separate single-target test](https://github.com/nlmehmet/ros2-robot-arm/actions/runs/46478676562), the largest final joint error was **0.004429 rad** (about 0.25°).

### AEROLAB

[UAV sensor experiments](https://github.com/nlmehmet/uav-ros2-fortress/tree/3879134e8df86b52eade3f209a7c758137164c55) · In progress

**Can a sensor report every sample and still give the wrong height?** In Gazebo Fortress, I compare the position of a quadrotor on a vertical test stand with height estimates from a simulated barometer. I pair readings by simulation time and replay the ROS 2 data with controlled changes.

| Replay | Matched pairs | Observation |
| --- | ---: | --- |
| Original recording | 80 | Simulation timestamps were 40 ms apart |
| One pressure reading removed | 79 | The gap doubled to 80 ms |
| Pressure increased by 0.25 Pa | 80 | Height estimates differed by 20.8 mm |

Counting samples caught the missing reading. Comparing the two height estimates exposed the pressure bias.

[Telemetry experiments](https://github.com/nlmehmet/uav-ros2-fortress/pull/1) · [Sensor timing study](https://github.com/nlmehmet/uav-ros2-fortress/pull/2) · [Reference run](https://github.com/nlmehmet/uav-ros2-fortress/actions/runs/49165354118)

### Humanoid locomotion

[ROS 2 humanoid model](https://github.com/nlmehmet/humanoid-ros2-humble)

How far can a simulated humanoid travel in 20 steps? I used IMU feedback to control a 20-joint model in Gazebo Fortress. Across three consecutive launches, the robot completed **20 alternating steps per run** and moved **1.764–1.770 m** forward in about 50 simulated seconds. These trials demonstrate slow, quasi-static stepping. Dynamic walking remains an open goal.

[![Twenty simulated steps in Gazebo Fortress](https://raw.githubusercontent.com/nlmehmet/humanoid-ros2-humble/49c1a88ca873bc21d4157e21ce9ed3ceaf2f62a6/docs/continuous.png)](https://github.com/nlmehmet/humanoid-ros2-humble/blob/main/docs/release.md)

[Read the report](https://github.com/nlmehmet/humanoid-ros2-humble/blob/main/docs/release.md) · [Inspect step measurements](https://github.com/nlmehmet/humanoid-ros2-humble/blob/main/evidence/43bce33/summary.txt) · [Run the simulation](https://github.com/nlmehmet/humanoid-ros2-humble/blob/main/docs/handoff.md)

## Control systems

| [Cart-pole dynamics](https://github.com/nlmehmet/cartpole-balance-control) | [ROS 2 cart-pole](https://github.com/nlmehmet/ros2-cartpole-control) |
| --- | --- |
| ![LQR balance simulation](https://raw.githubusercontent.com/nlmehmet/cartpole-balance-control/a0eb9fd3a13b1e875bd5b8ba23c231a21b2c6d50/results/lqr_balance.gif) | ![LQR replay from recorded ROS telemetry](https://raw.githubusercontent.com/nlmehmet/ros2-cartpole-control/c9829d978c0a9b1c3e686006483fad64df388ce0/docs/media/lqr.gif) |
| Compare PD and LQR on a nonlinear model integrated with RK4. LQR met the balance criterion for [25 of 30 sampled initial conditions](https://github.com/nlmehmet/cartpole-balance-control/actions/runs/46373899223). | Follow the feedback loop across ROS 2 Jazzy topics and services. The animation replays [654 recorded LQR state samples](https://github.com/nlmehmet/ros2-cartpole-control/actions/runs/46500367530). |

## Applied machine learning

[**CIFAR-10 classifier**](https://github.com/nlmehmet/cnn-image-classifier) · I trained a PyTorch CNN for 15 epochs per seed, selected checkpoints on validation data and evaluated each once on the held-out test set. Across three seeds, mean accuracy was **81.45%** with a sample standard deviation of **0.14 percentage points**.

[Study data](https://github.com/nlmehmet/cnn-image-classifier/blob/main/results/three_seed_2026-11-30.json) · [Training run](https://github.com/nlmehmet/cnn-image-classifier/actions/runs/46492751718)

## Other projects

- [UAV Search Planner](https://github.com/nlmehmet/uav-search-planner) explores civilian search and rescue in an [animated grid simulation](https://github.com/nlmehmet/uav-search-planner/blob/main/results/search_demo.gif).
- [Focus / Flow](https://github.com/nlmehmet/pomodoro-ai-pratik) combines a React timer with FastAPI and SQLite. [Browser tests](https://github.com/nlmehmet/pomodoro-ai-pratik/actions/runs/46492663316) cover task completion and persistence after reload.
- [CyberPulse](https://github.com/nlmehmet/cyperpulse) displays anomaly scores in Flask. [Offline checks](https://github.com/nlmehmet/cyperpulse/actions/runs/46382932861) cover local processing. Live integrations remain unverified.

## Türkçe

Bursa Uludağ Üniversitesi Robotik ve Yapay Zekâ ön lisans öğrencisiyim. ROS 2 ve Gazebo ile robot simülasyonları geliştiriyor, sensör kayıtlarıyla hareketlerin komutları ne kadar yakından izlediğini ölçüyorum. Robotik, gömülü yazılım ve uygulamalı yapay zekâ alanlarında staj fırsatlarına açığım.
