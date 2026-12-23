# Mehmet Onal

**Robotics and Artificial Intelligence student · Bursa Uludağ University · Türkiye**

I test how software and robots behave when the data changes. Two questions from my projects are why a feed can lose posts under HTTP 200 and how a sensor can report every sample but still give the wrong height.

I’m looking for a **summer 2027 internship** in software testing, robotics or applied AI.

[Portfolio](https://nlmehmet.github.io/) · [CV (PDF)](https://nlmehmet.github.io/Mehmet-Onal-CV.pdf) · [Türkçe](#türkçe)

## Akış QA

[Source](https://github.com/nlmehmet/akis-qa) · [Reproduce the bug](https://github.com/nlmehmet/akis-qa/blob/v0.3.0/docs/BUG-002.md) · [Nine passing CI jobs](https://github.com/nlmehmet/akis-qa/actions/runs/51087409308) · [Release v0.3.0](https://github.com/nlmehmet/akis-qa/releases/tag/v0.3.0)

A reader sees post 3, then someone deletes it. Asking for older posts should still return 2 and 1. The faulty version returns an empty page. Both versions report success. This independent test project checks the actual posts and the next cursor against a separate model.

| What ran | What the evidence shows |
| --- | --- |
| [Python and SQLite](https://github.com/nlmehmet/akis-qa/blob/v0.3.0/evidence/campaign.json) | 261 matching responses over 100 baseline walks. All four injected defects detected. |
| [Playwright](https://github.com/nlmehmet/akis-qa/tree/v0.3.0/evidence/web) | 36 checks across Chromium, Firefox and WebKit at two widths. |
| [Appium](https://github.com/nlmehmet/akis-qa/actions/runs/51087409308/job/157748380869) | One six-step scenario on an Android 14 emulator, including empty state and recovery. |
| [k6](https://github.com/nlmehmet/akis-qa/blob/v0.3.0/docs/PERFORMANCE.md) | Content assertions caught 80 wrong cursors in 240 successful HTTP responses. All 240 passed on replay with the fault disabled. |

The [three-agent workflow](https://github.com/nlmehmet/akis-qa/blob/v0.3.0/docs/CODEX.md) uses A2A messages and local MCP tools to run the baseline, introduce faults and review results. The agents use deterministic rules. All data is synthetic.

## Robotics and applied AI

### Humanoid locomotion

Three independent Gazebo runs completed **20 slow steps each**. The measured distances were 1.770, 1.764 and 1.768 m. These are simulation results for quasi-static stepping.

[![Measured motion in a 20-step simulation](https://raw.githubusercontent.com/nlmehmet/humanoid-ros2-humble/49c1a88ca873bc21d4157e21ce9ed3ceaf2f62a6/docs/continuous.png)](https://github.com/nlmehmet/humanoid-ros2-humble/blob/main/docs/release.md)

[ROS 2 model](https://github.com/nlmehmet/humanoid-ros2-humble) · [Step-by-step measurements](https://github.com/nlmehmet/humanoid-ros2-humble/blob/main/evidence/43bce33/summary.txt)

### Image classification

[PyTorch CNN on CIFAR-10](https://github.com/nlmehmet/cnn-image-classifier) · Each of three runs trained for 15 epochs. Checkpoints were selected on validation data. Test accuracies were 81.61%, 81.35% and 81.39%, averaging **81.45%**. The seed changed both initialization and the data split.

[Results by seed](https://github.com/nlmehmet/cnn-image-classifier/blob/main/results/three_seed_2026-11-30.json) · [Training run](https://github.com/nlmehmet/cnn-image-classifier/actions/runs/46492751718)

### Robot arm and sensors

[Six-axis arm](https://github.com/nlmehmet/ros2-robot-arm) · A physical STM32 joystick commands six simulated joints. The [hardware-free demo](https://github.com/nlmehmet/ros2-robot-arm/blob/d1c084528e62325de1b73fab0f3fc08b9404b2d4/docs/quickstart.md#gazebo-window) runs an eight-second trajectory. A [separate target test](https://github.com/nlmehmet/ros2-robot-arm/actions/runs/46478676562) measured a maximum final joint error of 0.004429 rad.

[AEROLAB](https://github.com/nlmehmet/uav-ros2-fortress/blob/3879134e8df86b52eade3f209a7c758137164c55/docs/lessons/02-sensor-timing.md) · Removing one sample doubled a 40 ms interval. Adding a 0.25 Pa bias kept all 80 pairs but shifted estimated height by 20.8 mm. The first fault was visible in timestamps. The second required a reference measurement.

<details>
<summary>Arm images and control experiments</summary>

| Arm model in RViz | Gazebo Fortress test session |
| --- | --- |
| [![Six-axis arm model in RViz](https://raw.githubusercontent.com/nlmehmet/ros2-robot-arm/932a574bdc82758e7ced904b106f06271e31cd51/docs/media/rviz-reference.png)](https://github.com/nlmehmet/ros2-robot-arm) | [![Gazebo window with reference_arm in the entity tree](media/gazebo-view.png)](media/gazebo-view.png) |

## Control systems

| [Cart-pole dynamics](https://github.com/nlmehmet/cartpole-balance-control) | [ROS 2 cart-pole](https://github.com/nlmehmet/ros2-cartpole-control) |
| --- | --- |
| ![LQR balance simulation](https://raw.githubusercontent.com/nlmehmet/cartpole-balance-control/a0eb9fd3a13b1e875bd5b8ba23c231a21b2c6d50/results/lqr_balance.gif) | ![LQR replay from recorded ROS telemetry](https://raw.githubusercontent.com/nlmehmet/ros2-cartpole-control/c9829d978c0a9b1c3e686006483fad64df388ce0/docs/media/lqr.gif) |
| Compare PD and LQR on a nonlinear model integrated with RK4. LQR met the balance criterion for [25 of 30 sampled initial conditions](https://github.com/nlmehmet/cartpole-balance-control/actions/runs/46373899223). | Follow the feedback loop across ROS 2 Jazzy topics and services. The animation replays [654 recorded LQR state samples](https://github.com/nlmehmet/ros2-cartpole-control/actions/runs/46500367530). |

</details>

## Other projects

- [UAV Search Planner](https://github.com/nlmehmet/uav-search-planner) explores civilian search and rescue in an [animated grid simulation](https://github.com/nlmehmet/uav-search-planner/blob/main/results/search_demo.gif).
- [Focus / Flow](https://github.com/nlmehmet/pomodoro-ai-pratik) combines a React timer with FastAPI and SQLite. [Browser tests](https://github.com/nlmehmet/pomodoro-ai-pratik/actions/runs/46492663316) cover task completion and persistence after reload.
- [CyberPulse](https://github.com/nlmehmet/cyperpulse) displays anomaly scores in Flask. [Offline checks](https://github.com/nlmehmet/cyperpulse/actions/runs/46382932861) cover local processing. Live integrations remain unverified.

## Türkçe

Bursa Uludağ Üniversitesi Robotik ve Yapay Zekâ ön lisans öğrencisiyim. 2027 yazında yazılım testi, robotik veya uygulamalı yapay zekâ alanında 30 iş günlük zorunlu staj yapmak istiyorum. [Akış QA hata raporunda](https://github.com/nlmehmet/akis-qa/blob/v0.3.0/docs/BUG-002.md) bir gönderi silindiğinde iki eski gönderinin neden görünmediğini aynı istekle karşılaştırabilirsiniz.

*I use AI assistance for coding and testing. The linked runs and reports show what was measured and where the tests stop.*
