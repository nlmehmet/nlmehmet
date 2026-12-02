<div align="center">

# Mehmet Onal

**Robotics & AI · Control Systems · Embedded Software**

Robotics and Artificial Intelligence associate degree student at Bursa Uludag University, Türkiye.

Building reproducible simulations, feedback controllers and applied machine learning systems.

[**Engineering portfolio ↗**](https://nlmehmet.github.io/) · [**Repositories ↗**](https://github.com/nlmehmet?tab=repositories)

Open to internships in robotics, embedded software and applied AI.

</div>

## Featured engineering projects

### [01 · ROS 2 Robot Arm](https://github.com/nlmehmet/ros2-robot-arm)

**Six-axis robotic manipulator simulation with STM32 joystick integration**

<table>
<tr>
<td width="54%"><a href="https://github.com/nlmehmet/ros2-robot-arm"><img src="https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/932a574bdc82758e7ced904b106f06271e31cd51/docs/media/rviz-reference.png" alt="Actual RViz rendering of the six-axis reference arm" width="100%"></a></td>
<td width="46%">
<b>ROS 2 Humble · Gazebo Fortress · C++17 · Python · STM32</b><br><br>
URDF/Xacro model, guarded trajectories, serial joystick transport and joint-state feedback.<br><br>
<b>0.004429 rad</b> largest endpoint error in one nominal simulated goal.<br>
<b>5 ROS packages</b> built in the recorded integration run.<br><br>
<a href="https://github.com/nlmehmet/ros2-robot-arm/actions/runs/46478676562">Integration evidence</a> · <a href="https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/83a9b1ed2b408ff23b5e14008d2b51ef307a0861/docs/media/stm32-joint-feedback.gif">Telemetry animation</a> · <a href="https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/83a9b1ed2b408ff23b5e14008d2b51ef307a0861/docs/media/simulation-tracking-evidence.svg">Tracking chart</a>
</td>
</tr>
</table>

<sub>Actual RViz reference model and recorded simulation results. Physical robot and real-device acceptance are separate verification steps.</sub>

### Control systems & machine learning

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nlmehmet/cartpole-balance-control"><img src="https://raw.githubusercontent.com/nlmehmet/cartpole-balance-control/a0eb9fd3a13b1e875bd5b8ba23c231a21b2c6d50/results/lqr_balance.gif" alt="Cart-pole LQR simulation animation" width="100%"></a><br>
<b><a href="https://github.com/nlmehmet/cartpole-balance-control">02 · Cart-Pole Balance Control</a></b><br>
Nonlinear dynamics, RK4 integration, PD and LQR control.<br><br>
<b>25/30</b> successful sampled initial conditions for LQR under the documented simulation criterion.<br><br>
<code>Python</code> <code>NumPy</code> <code>SciPy</code><br>
<a href="https://github.com/nlmehmet/cartpole-balance-control/actions/runs/46373899223">Numerical verification</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/nlmehmet/cnn-image-classifier"><img src="https://raw.githubusercontent.com/nlmehmet/cnn-image-classifier/0f05e70eb79c1f723469b5176c259d37f97a2d8a/results/confusion_matrix.png" alt="Historical CNN confusion matrix, separate from corrected study" width="100%"></a><br>
<b><a href="https://github.com/nlmehmet/cnn-image-classifier">03 · CNN Image Classifier</a></b><br>
CIFAR-10 classification with validation-based checkpoint selection.<br><br>
<b>81.45%</b> mean held-out test accuracy across three 15-epoch runs. Image above is historical, not from that corrected study.<br><br>
<code>Python</code> <code>PyTorch</code><br>
<a href="https://github.com/nlmehmet/cnn-image-classifier/actions/runs/46492751718">Three-seed experiment</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nlmehmet/ros2-cartpole-control"><img src="https://raw.githubusercontent.com/nlmehmet/ros2-cartpole-control/c9829d978c0a9b1c3e686006483fad64df388ce0/docs/media/lqr.gif" alt="ROS 2 cart-pole animation reconstructed from recorded LQR simulation telemetry" width="100%"></a><br>
<b><a href="https://github.com/nlmehmet/ros2-cartpole-control">04 · ROS 2 Cart-Pole</a></b><br>
Distributed PID/LQR feedback loop with ROS 2 topics, services and CSV telemetry.<br><br>
<b>654</b> recorded LQR state samples visualized.<br><br>
<code>ROS 2 Jazzy</code> <code>Python</code><br>
<a href="https://github.com/nlmehmet/ros2-cartpole-control/actions/runs/46500367530">ROS integration run</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/nlmehmet/pomodoro-ai-pratik"><img src="https://raw.githubusercontent.com/nlmehmet/pomodoro-ai-pratik/4ca48d37df0cd98ea17fc31cac7285fd91a08cd2/docs/media/pomodoro-1200.png" alt="Actual browser-tested Pomodoro task workspace" width="100%"></a><br>
<b><a href="https://github.com/nlmehmet/pomodoro-ai-pratik">05 · Focus / Flow</a></b><br>
Local full-stack task workspace with timer, task persistence and API validation.<br><br>
Browser regression covers task completion, reload persistence and two viewport sizes.<br><br>
<code>FastAPI</code> <code>React</code> <code>SQLite</code><br>
<a href="https://github.com/nlmehmet/pomodoro-ai-pratik/actions/runs/46492663316">Browser verification</a>
</td>
</tr>
</table>

### Additional work

| Project | Focus | Evidence |
| --- | --- | --- |
| [CyberPulse](https://github.com/nlmehmet/cyperpulse) | Defensive analytics, anomaly scoring, Flask dashboard | [Offline checks](https://github.com/nlmehmet/cyperpulse/actions/runs/46382932861) · [Archived dashboard](https://raw.githubusercontent.com/nlmehmet/cyperpulse/71a3afcfebfee736dd3bd47de0a83a8c2343ac25/Screenshot%202026-04-22%20150250.jpg); live integrations unverified |
| [UAV Search Planner](https://github.com/nlmehmet/uav-search-planner) | Educational civilian search simulation | Historical synthetic experiments; no field validation |

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Robotics & embedded | ROS 2, Gazebo, RViz, URDF/Xacro, STM32, C++ |
| Control & numerical methods | Python, NumPy, SciPy, RK4, PID, LQR |
| Artificial intelligence | PyTorch, CNNs, scikit-learn, experiment validation |
| Application development | FastAPI, React, Flask, SQLite |
| Engineering workflow | Git, Linux, GitHub Actions, regression testing |

## Engineering principles

Reproducible experiments · Explicit interfaces · Measured results · Safety-aware design

I distinguish historical experiments from newly verified results, and simulation evidence from physical hardware validation. Project repositories contain the implementation details, limitations and linked verification records.

## Türkçe

Bursa Uludağ Üniversitesi Robotik ve Yapay Zekâ ön lisans öğrencisiyim. Robotik yazılım, kontrol sistemleri, gömülü sistemler ve uygulamalı makine öğrenmesi üzerine projeler geliştiriyorum. Robotik, gömülü yazılım ve yapay zekâ alanlarında staj fırsatlarına açığım.

<div align="center">

**Explore the code. Review the evidence.**

[Portfolio website](https://nlmehmet.github.io/) · [All repositories](https://github.com/nlmehmet?tab=repositories)

</div>
