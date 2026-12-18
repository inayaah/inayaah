<div align="center">

<img src="assets/profile-header.svg" alt="Inaayah — Artificial Intelligence Undergraduate, Nanchang University" width="100%" />

# Inaayah (Pinky Jannatul Ferdous)

**Artificial Intelligence Undergraduate · Nanchang University, China**

[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--5331--115X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0004-5331-115X) [![LinkedIn](https://img.shields.io/badge/LinkedIn-inayaah-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/inayaah) [![University email](https://img.shields.io/badge/Email-NCU-0A66C2?logo=maildotru&logoColor=white)](mailto:2017224134@email.ncu.edu.cn) [![Open to](https://img.shields.io/badge/Open%20to-Master's%20%26%20PhD%20positions-2EA44F)](#open-to-masters-and-phd-positions)

</div>

---

I am an undergraduate in Artificial Intelligence at Nanchang University. My main focus is **efficient AI on edge devices**, and in **AI for Science** I have also applied ML to materials science, studying how reliable ML screening is. In both, I care about careful evaluation and reproducible experiments.

## Research Interests

- **Efficient AI** — lightweight, fast machine-learning models that stay accurate under tight memory, compute and energy budgets
- **Edge AI & TinyML** — running ML directly on microcontrollers (STM32, ESP32)
- **Hardware fingerprinting** — identifying devices from their physical signals, for in-vehicle and IoT security
- **AI for Science** — reliable machine-learning screening of crystal materials
- **Future directions** — efficient AI for robotics and embodied intelligence, and reliable, efficient ML for scientific discovery

## Current Research

| | Efficient AI on edge devices | AI for Science |
|---|---|---|
| **Focus** | TinyML · embedded and in-vehicle ML | Materials informatics |
| **Current work** | **ECU fingerprinting** — comparing lightweight models (decision trees, random forests, small neural networks) for identifying electronic control units from CAN-bus voltage signals, aiming at deployment on STM32 / ESP32 | **Crystal stability prediction** — studying ML approaches to predicting crystal stability, and how the coverage of the reference convex hull affects model evaluation |
| **Status** | Ongoing, School of AI lab | Ongoing |

## Research Agenda

My main goal is **efficient AI that runs on real devices**, not only in simulation. Next, I plan to work on:

- **From laptop to microcontroller** — deploying compressed models (int8 quantization, small CNNs, tree ensembles) on STM32 / ESP32 and measuring real latency, memory and energy, starting with my facial expression model and the ECU fingerprinting models
- **Model compression for TinyML** — quantization, pruning and knowledge distillation, and how much accuracy each really costs on-device
- **Reliable edge AI** — models that stay accurate when conditions change (new devices, noise, distribution shift), with honest evaluation
- **Reliable ML for materials** — evaluation protocols for crystal-stability screening that reflect real discovery settings

In graduate study, I aim to research **efficient and trustworthy on-device machine learning**, extend it towards **robotics and embodied intelligence**, and keep applying reliable ML to **AI for Science**.

## Featured Projects

### 🙂 [Facial Expression Recognition: from a 132 MB SVM to a real-time 152 KB CNN](https://github.com/inayaah/facial-expression-recognition)
*Course project (Sep 2026), extended with an edge-AI study and a live webcam app (Dec 2026)*

Recognises angry, happy, sad and neutral faces (FER-2013), then shrinks the model for embedded devices.

- Original HOG + RBF-SVM system: 62.7 % accuracy, reproduced exactly, but a 132 MB model
- Compared six smaller alternatives under the same protocol (tune on PublicTest, test once on PrivateTest)
- Tiny int8 CNN: **71.2 %** with a **75 KB** model (1,767× smaller); stronger v2: **74.8 % ± 0.2** (3 seeds) with **152 KB**
- v3 trained on FER+ (10-person) labels: **85.5 %** on those labels at the same **152 KB** (v2: 74.0 %)
- Live webcam app labels every face in real time (~9 ms per frame on a laptop CPU)

### 💎 [Diamond Value-Tier Classifier](https://github.com/Hades-Highness/diamond-value-tier-classifier)
*Course group project with [@Hades-Highness](https://github.com/Hades-Highness)*

An end-to-end tabular ML pipeline that classifies diamonds into ordered value tiers.

- Physics-based repair of inconsistent measurements in the raw data
- Ordinal ensemble reaching about **0.96 cross-validated Macro-F1**
- Versioned experiments for reproducible comparison of model variants
- Robust reading of messy input files

### 🔋 [Low-Power Multi-Sensor Data Acquisition Terminal](https://github.com/inayaah/stm32-low-power-daq)
*Course project, Embedded Real-Time Systems*

A low-power environmental sensing terminal on an STM32L476 microcontroller with FreeRTOS.

- Four decoupled RTOS tasks that talk only through queues, mutexes, an event group and a queue set
- Custom binary UART protocol with CRC-8 and a resynchronising receiver state machine
- Low-power design: tickless idle, sensor power gating and one-shot sensor modes
- KiCad schematic; firmware builds with 0 warnings, and 10/10 host-side unit tests pass

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white) ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2E8B57) ![KiCad](https://img.shields.io/badge/KiCad-314CB0?logo=kicad&logoColor=white)

## Open to Master's and PhD positions

I am looking for **Master's and PhD positions** in efficient AI, edge AI / TinyML or AI for Science. If my interests fit your group, I would be glad to hear from you.

## Contact

- University email: [2017224134@email.ncu.edu.cn](mailto:2017224134@email.ncu.edu.cn)
- Personal email: [inayaah400@gmail.com](mailto:inayaah400@gmail.com)
- ORCID: [0009-0004-5331-115X](https://orcid.org/0009-0004-5331-115X)
- LinkedIn: [linkedin.com/in/inayaah](https://www.linkedin.com/in/inayaah)
