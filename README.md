# Abdullah Aqeel Khan

**Computer Engineering @ NUST · Edge AI & TinyML · RISC-V / Digital Design (Verilog) · Systems Simulation (C++17 / Java)**

[![GitHub](https://img.shields.io/badge/GitHub-abdullahaqeelk-181717?style=flat-square&logo=github)](https://github.com/abdullahaqeelk)
[![Core Stack](https://img.shields.io/badge/Core_Stack-Python%20%7C%20C%2B%2B17%20%7C%20Java%20%7C%20SystemVerilog-00599C?style=flat-square)](https://github.com/abdullahaqeelk?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-TinyML%20%26%20Edge%20AI%20%7C%20Computer%20Architecture%20%7C%20Simulation-2ea44f?style=flat-square)](#featured-projects)

Computer Engineering undergraduate at the **National University of Sciences and Technology (NUST)**, Islamabad — CGPA 3.92/4.00, NUST High Achiever Award four consecutive semesters.

I build **embedded ML on edge hardware** (`TensorFlow Lite`, `Raspberry Pi`), **RISC-V processor cores** (`SystemVerilog`), and **algorithm-driven systems simulators** (`C++17`, `Java`) — usually starting from a research paper and turning it into working code.

> **Seeking:** research internships and roles in **Edge AI / Embedded ML**, **Computer Architecture & Digital Design**, and **Systems Software (C++)**.

---

## Featured Projects

| Project | Domain & Stack | Engineering Summary |
| :--- | :--- | :--- |
| **[Autonomous RC Car — End-to-End TinyML Steering](https://github.com/abdullahaqeelk/autonomous-rc-car-tinyml)** | **Edge AI / IoT** · `Python` · `TensorFlow Lite` · `OpenCV` · `Raspberry Pi Zero 2W` | NVIDIA **PilotNet** CNN trained on self-collected driving data, **INT8-quantised** to TFLite and deployed on a Pi Zero 2W for real-time steering. Full pipeline: Picamera2 capture → ROI cropping → training and validation → on-device inference with `pigpio` servo control. |
| **[Ontario Electricity Demand Forecasting](https://github.com/abdullahaqeelk/ontario-electricity-demand-forecasting)** | **Time-Series ML** · `Python` · `TensorFlow / Keras` · `pandas` · `Jupyter` | One-hour-ahead hourly demand forecasting on **17,520 real IESO observations** (Ontario, 2022–2023). Chronological 80/20 split with the scaler fit on training data only, 24-hour input window, LSTM and GRU against a same-hour-yesterday baseline. **GRU reached 1.24% MAPE (196.7 MW MAE) against the baseline's 4.82%** — a ~3.9× error reduction. Seeded and fully reproducible; every notebook cell executed. |
| **[32-bit RISC-V Processor (RV32IM)](https://github.com/abdullahaqeelk/RISC-V-32-bit-Processor-with-M-extension)** | **Computer Architecture / Digital Design** · `SystemVerilog` · `Verilog` · `Vivado` | Complete **RV32I** core extended with the **M extension** through a hardware multiplier co-processor. Single-cycle, multicycle and pipelined implementations, synthesised and verified on Vivado. |
| **[Adaptive Traffic Flow Optimization System](https://github.com/abdullahaqeelk/traffic-flow-optimization)** | **Graph Algorithms / ITS** · `C++17` · `Raylib` | Urban traffic simulator over an 11-city Pakistani road network with **50,000 vehicle agents**. Heap-based **Dijkstra** rerouting on live congestion weights (~33× faster than O(V²) at V = 1000), **BPR** travel-time model, Longest-Queue-First adaptive signals, backpressure capacity limits, and P95 delay / throughput metrics. |
| **[Autonomous Drone Fleet Coordination Simulator](https://github.com/abdullahaqeelk/drone-fleet-coordination-simulator)** | **Control & Robotics** · `Java` · `JavaFX` | Decentralised multi-quadrotor simulator: Newton–Euler 6-DOF dynamics with exponential-map rotation updates, PD control with gravity compensation, second-order **consensus formation control**, inverse-square **potential-field collision avoidance**, and range-limited lossy communication. Config-driven with CSV telemetry. |
| **[Virtual Memory & TLB Simulator](https://github.com/abdullahaqeelk/Memory_Simulator_System)** | **OS Architecture** · `C++` · `Raylib` | Models the full MMU pipeline — TLB caching, page-table walks, dirty-page write-backs — and compares **FIFO, LRU** (O(1) hash map + list) and **Optimal (Bélády)** replacement, reporting page-fault rates and **Effective Access Time**. |

---

## Also Built

- **Password-Based Digital Security System** (`Digital Logic` · breadboard) — four-stage register-IC design: storage, comparison with buzzer alert, secret-key XOR encryption, and decryption to a 7-segment display.

---

## Technical Skills

| | |
| :--- | :--- |
| **Languages** | `Python` · `C++17` · `C` · `Java` · `Verilog HDL` · `SystemVerilog` |
| **ML & Edge AI** | `TensorFlow / Keras` · `TensorFlow Lite (INT8)` · `PyTorch` · `OpenCV` · `NumPy` · `pandas` · `scikit-learn` · `Matplotlib` |
| **Embedded & Hardware** | `Raspberry Pi` · `Arduino` · `Vivado` · `Picamera2` · `pigpio / gpiozero` · `Proteus (incl. PCB)` · `LTspice` · `AutoCAD` |
| **Systems & Tools** | `Raylib` · `JavaFX` · `Jupyter` · `Git` · `Linux / SSH` · `Visual Studio` · `Doxygen` |

---

## Contact

- **GitHub:** [github.com/abdullahaqeelk](https://github.com/abdullahaqeelk)
