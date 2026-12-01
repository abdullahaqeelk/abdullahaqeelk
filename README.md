# Abdullah Aqeel Khan

**Computer Engineering @ NUST | Edge AI & TinyML · RISC-V / Digital Design (Verilog) · Systems Simulation (C++17 / Java)**

[![GitHub Profile](https://img.shields.io/badge/GitHub-abdullahaqeelk-181717?style=flat-square&logo=github)](https://github.com/abdullahaqeelk)
[![Core Stack](https://img.shields.io/badge/Core_Stack-Python%20%7C%20C%2B%2B17%20%7C%20Java%20%7C%20Verilog%20%7C%20SystemVerilog-00599C?style=flat-square)](https://github.com/abdullahaqeelk?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-TinyML%20%26%20Edge%20AI%20%7C%20Computer%20Architecture%20%7C%20Simulation-2ea44f?style=flat-square)](#featured-projects)

I'm a Computer Engineering undergraduate at the **National University of Sciences and Technology (NUST)**, Islamabad (CGPA 3.92 / 4.00, NUST High Achiever Award ×4). I build **end-to-end embedded ML on edge hardware (`TensorFlow Lite`, `Raspberry Pi`)**, **RISC-V processor cores (`Verilog` / `SystemVerilog`)**, **time-series forecasting models (`TensorFlow / Keras`)**, and **algorithm-driven systems simulators (`C++17`, `Java`)** — usually starting from a research paper and turning it into working code.

> **Seeking:** Research internships and roles in **Edge AI / Embedded ML**, **Computer Architecture & Digital Design**, and **Systems Software (`C++`)**.

---

## Featured Projects

| Project | Domain & Stack | Engineering Summary |
| :--- | :--- | :--- |
| **[Autonomous RC Car — End-to-End TinyML Steering](https://github.com/abdullahaqeelk/autonomous-rc-car-tinyml)** | **Edge AI / IoT** · `Python` · `TensorFlow Lite` · `OpenCV` · `Raspberry Pi Zero 2W` | NVIDIA **PilotNet** CNN trained on self-collected driving data, **INT8-quantized** to TFLite and deployed on a Pi Zero 2W for real-time steering. Full pipeline: Picamera2 data collection → ROI cropping → training & validation → on-device inference with `pigpio` servo control. |
| **[Ontario Electricity Demand Forecasting](https://github.com/abdullahaqeelk/ontario-electricity-demand-forecasting)** | **Time-Series ML** · `Python` · `TensorFlow / Keras` · `pandas` · `Jupyter` | One-hour-ahead hourly demand forecasting on **17,520 real IESO observations** (Ontario, 2022–2023). Chronological 80/20 split with the scaler fit on training data only, 24-hour input window, **LSTM** and **GRU** against a same-hour-yesterday baseline. GRU reached **1.24 % MAPE (196.7 MW MAE)** against the baseline's 4.82 % — a ~3.9× error reduction. Seeded and fully reproducible. |
| **[32-bit RISC-V Processor with M Extension](https://github.com/abdullahaqeelk/RISC-V-32-bit-Processor-with-M-extension)** | **Computer Architecture / Digital Design** · `SystemVerilog` · `Verilog` · `Vivado` | Complete **RV32I** core extended with the **M extension** through a hardware multiplier co-processor. Single-cycle, multicycle and pipelined implementations, synthesised and verified on Vivado. |
| **[Adaptive Traffic Flow Optimization System](https://github.com/abdullahaqeelk/traffic-flow-optimization)** | **Graph Algorithms / ITS** · `C++17` · `Raylib` | Urban traffic simulator over an 11-city Pakistani road network with **50K vehicle agents**. Heap-based **Dijkstra** rerouting on live congestion weights (~33× faster than O(V²) at V = 1000), **BPR** travel-time model, Longest-Queue-First adaptive signals, backpressure capacity limits, and P95 delay / throughput metrics. |
| **[Autonomous Drone Fleet Coordination Simulator](https://github.com/abdullahaqeelk/drone-fleet-coordination-simulator)** | **Control & Robotics** · `Java` · `JavaFX` | Decentralized multi-quadrotor simulator: Newton–Euler 6-DOF dynamics with exponential-map rotation updates, PD control with gravity compensation, second-order **consensus formation control**, inverse-square **potential-field collision avoidance**, and range-limited lossy communication. Config-driven with CSV telemetry. |
| **[Virtual Memory & TLB Simulator](https://github.com/abdullahaqeelk/Memory_Simulator_System)** | **OS Architecture** · `C++` · `Raylib` | Models the full MMU pipeline — TLB caching, page-table walks, dirty-page disk write-backs — and compares **FIFO, LRU (O(1) hash map + list) and Optimal (Bélády)** replacement, reporting page-fault rates and **Effective Access Time (EAT)**. |

---

## Hardware & Digital Design

- **32-bit RISC-V Core (`RV32IM`)** (`Verilog` · `SystemVerilog` · `Vivado`) — Single-cycle, pipelined, and multicycle implementations with the **M extension** (hardware multiply/divide) through a dedicated multiplier co-processor. *(Featured above.)*
- **Password-Based Digital Security System** (`Digital Logic` · breadboard) — Four-stage register-IC design: storage, comparison with buzzer alert, secret-key XOR encryption, and decryption to a 7-segment display.

---

## Technical Skills

- **Languages:** `Python` · `C++ (C++17)` · `C` · `Java` · `Verilog HDL` · `SystemVerilog`
- **Machine Learning & Edge AI:** `TensorFlow / Keras` · `TensorFlow Lite (INT8)` · `PyTorch` · `OpenCV` · `NumPy` · `pandas` · `scikit-learn` · `Matplotlib`
- **Embedded & Hardware:** `Raspberry Pi` · `Arduino` · `Vivado` · `Picamera2` · `pigpio / gpiozero` · `Proteus (incl. PCB)` · `LTspice` · `AutoCAD`
- **Systems & Tools:** `Raylib` · `JavaFX` · `Jupyter` · `Visual Studio` · `Doxygen` · `Git` · `Linux / SSH`

---

## Highlights

- 🏆 **NUST High Achiever Award** — four consecutive semesters

---

## Contact

- **GitHub:** [github.com/abdullahaqeelk](https://github.com/abdullahaqeelk)
<!-- Add your email / LinkedIn here, e.g.
- **Email:** [you@example.com](mailto:you@example.com)
- **LinkedIn:** [linkedin.com/in/your-handle](https://linkedin.com/in/your-handle)
-->
