# Mehmet Onal

**Robotics & Artificial Intelligence | Control Systems | Embedded Software**

Robotics and Artificial Intelligence associate degree student at Bursa Uludag University. I build and test simulation, numerical control, embedded communication and applied machine learning projects, with an emphasis on reproducibility and clear engineering evidence.

[Portfolio website](https://nlmehmet.github.io/)

## Featured engineering projects

| Project | Engineering focus | Evidence |
|---|---|---|
| [ROS 2 Robot Arm](https://github.com/nlmehmet/ros2-robot-arm) | Six-axis reference model, ROS 2 Humble, Gazebo Fortress, STM32 transport | [Headless simulation and virtual serial CI](https://github.com/nlmehmet/ros2-robot-arm/actions/runs/46489065781); integrated on main, physical acceptance pending |
| [Cart-Pole Balance Control](https://github.com/nlmehmet/cartpole-balance-control) | Nonlinear dynamics, RK4, PD and LQR, sampled trajectories | [Numerical CI](https://github.com/nlmehmet/cartpole-balance-control/actions/runs/46373899223), existing plots and animation |
| [ROS 2 Cart-Pole](https://github.com/nlmehmet/ros2-cartpole-control) | ROS 2 Jazzy, simulation, LQR/PID, CSV telemetry | [Integration CI](https://github.com/nlmehmet/ros2-cartpole-control/actions/runs/46500367530) |
| [CNN Image Classifier](https://github.com/nlmehmet/cnn-image-classifier) | PyTorch, CIFAR-10, validation-based checkpoint selection | [Three-seed study](https://github.com/nlmehmet/cnn-image-classifier/actions/runs/46492751718), 15 epochs per seed; mean held-out test accuracy 81.45% |
| [Pomodoro AI Pratik](https://github.com/nlmehmet/pomodoro-ai-pratik) | FastAPI, React, SQLite persistence | [API and browser verification](https://github.com/nlmehmet/pomodoro-ai-pratik/actions/runs/46492663316) |
| [CyberPulse](https://github.com/nlmehmet/cyperpulse) | Defensive analytics, Flask, pandas, anomaly scoring | [Offline validation](https://github.com/nlmehmet/cyperpulse/actions/runs/46382932861); live integrations unverified |

## Engineering evidence

[![Actual RViz reference model](https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/932a574bdc82758e7ced904b106f06271e31cd51/docs/media/rviz-reference.png)](https://github.com/nlmehmet/ros2-robot-arm)

RViz rendering of the actual illustrative URDF/Xacro model, not a physical robot or Gazebo GUI motion capture.

[![Robot arm measured tracking errors](https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/83a9b1ed2b408ff23b5e14008d2b51ef307a0861/docs/media/simulation-tracking-evidence.svg)](https://github.com/nlmehmet/ros2-robot-arm)  
[Measured joystick telemetry animation](https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/83a9b1ed2b408ff23b5e14008d2b51ef307a0861/docs/media/stm32-joint-feedback.gif) · 60 recorded feedback samples, 31 animation frames. Hosted simulation only.

<table><tr><td width="50%"><a href="https://github.com/nlmehmet/cartpole-balance-control"><img alt="Archived LQR balancing simulation" src="https://raw.githubusercontent.com/nlmehmet/cartpole-balance-control/a0eb9fd3a13b1e875bd5b8ba23c231a21b2c6d50/results/lqr_balance.gif" width="100%"></a><br>Cart-pole — existing LQR simulation animation</td><td width="50%"><a href="https://github.com/nlmehmet/cnn-image-classifier"><img alt="Archived CNN confusion matrix" src="https://raw.githubusercontent.com/nlmehmet/cnn-image-classifier/0f05e70eb79c1f723469b5176c259d37f97a2d8a/results/confusion_matrix.png" width="100%"></a><br>CNN — historical experiment, not corrected benchmark</td></tr></table>

[![CyberPulse archived dashboard](https://raw.githubusercontent.com/nlmehmet/cyperpulse/71a3afcfebfee736dd3bd47de0a83a8c2343ac25/Screenshot%202026-04-22%20150250.jpg)](https://github.com/nlmehmet/cyperpulse)

CyberPulse — archived dashboard image, not independently verified live operation.

[![Actual tested Pomodoro desktop UI](https://raw.githubusercontent.com/nlmehmet/pomodoro-ai-pratik/4ca48d37df0cd98ea17fc31cac7285fd91a08cd2/docs/media/pomodoro-1200.png)](https://github.com/nlmehmet/pomodoro-ai-pratik)

Pomodoro browser regression with disposable synthetic tasks. [Mobile screenshot](https://raw.githubusercontent.com/nlmehmet/pomodoro-ai-pratik/4ca48d37df0cd98ea17fc31cac7285fd91a08cd2/docs/media/pomodoro-390.png).

[![ROS 2 Cart-Pole measured telemetry](https://raw.githubusercontent.com/nlmehmet/ros2-cartpole-control/c9829d978c0a9b1c3e686006483fad64df388ce0/docs/media/lqr.gif)](https://github.com/nlmehmet/ros2-cartpole-control)

80-frame animation from 654 original LQR simulation samples; not physical hardware.

## Technical toolkit

**Robotics:** ROS 2, Gazebo, URDF/Xacro, STM32 · **Numerical engineering:** Python, NumPy, SciPy, control theory · **AI:** PyTorch, experiment validation · **Software:** FastAPI, React, SQLite, Git, Linux, GitHub Actions

## Engineering approach

- Preserve historical experimental results and distinguish them from newly verified tests.
- Use repeatable simulations, explicit interfaces, and regression testing.
- Keep simulation evidence separate from hardware acceptance.

[View GitHub repositories](https://github.com/nlmehmet?tab=repositories)
