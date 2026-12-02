# Embedded Power Systems

![MCU](https://img.shields.io/badge/MCU-nRF52840-00A9CE)
![RTOS](https://img.shields.io/badge/Zephyr-nRF%20Connect%20SDK-6b46c1)
![Focus](https://img.shields.io/badge/focus-battery%20%C2%B7%20power%20management-dd6b20)
[![CI](https://github.com/FaizanSSDQ/Embedded-Power-Systems/actions/workflows/ci.yml/badge.svg)](https://github.com/FaizanSSDQ/Embedded-Power-Systems/actions/workflows/ci.yml)

Power-device design and the firmware that runs it: Li-ion charging and boost conversion, load
switching and protection, current and energy measurement, battery state-of-charge and runtime
estimation, and low-power operation for battery- and solar-powered devices.

Each project keeps its decision logic in a portable C core that is host-tested in CI, and checks
the design against simulated hardware before the board is built.

![FieldPower: 96 hours in the field](field-sensor-power-hub/docs/deployment.png)

## Projects

| Project | Hardware | Highlights | Status |
|---|---|---|---|
| [FieldPower: BLE field sensor power hub](field-sensor-power-hub) | nRF52840, TP4586, INA3221, TPS22918 | Two scheduled 5 V sensor ports from one Li-ion cell and a solar panel; rail sequencing, inrush blanking, three protection layers, exponential back-off; coulomb counting with OCV re-anchoring (0.6 % worst error over 96 h); SoC-based load shedding; BLE GATT control; about 12 µA idle (estimated) | ✅ Firmware, tests and simulation · hardware bring-up next |

## Layout

```
<project>/
├── core/      portable C: all decisions, no RTOS, no hardware access
├── src/       Zephyr application: drivers, BLE, storage
├── boards/    devicetree overlays
├── tests/     host unit tests (make test)
├── sim/       hardware models driving the same core (make sim)
├── tools/     figure scripts
└── docs/      figures
```

---
## 👤 About the Author

**Faizan Saleem Siddiqui**, Embedded Firmware Engineer | Visiting Faculty | Research Scholar

Electronics engineer with 2+ years of experience in embedded systems and firmware development.
I build firmware for **BLE wearables** and **Bluetooth TWS audio devices** on Nordic nRF52 (Zephyr /
nRF Connect SDK), including **secure OTA updates (MCUboot, signed images)**, **low-power battery
management** and **charging-case firmware**. My background also covers STM32 and ESP32 with
FreeRTOS, real-time data acquisition, digital signal processing, industrial IoT, and Python tooling
for data, automation and machine learning.

- 🎓 MS Electronics, Quaid-i-Azam University, Islamabad (BS Electronics: 1st position, merit scholar)
- 🧑‍🏫 Visiting Faculty Member, Quaid-i-Azam University: teaching Real-Time Systems (STM32, FreeRTOS),
  Microcontroller Interfacing (ESP32) and AI/ML on Embedded Devices (TinyML)
- 🔬 Former Research Assistant, Autonomous Vehicle Engineering (COMSIP Lab, QAU)
- 🌍 Open to embedded / firmware engineering opportunities worldwide

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Faizan%20Saleem%20Siddiqui-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faizan-saleem-siddiqui-4411bb247/)
[![GitHub](https://img.shields.io/badge/GitHub-FaizanSSDQ-181717?logo=github&logoColor=white)](https://github.com/FaizanSSDQ)
[![Email](https://img.shields.io/badge/Email-faizansaleemsdq%40yahoo.com-6001D2?logo=yahoo&logoColor=white)](mailto:faizansaleemsdq@yahoo.com)

<p align="center">
  <a href="https://faizanssdq.github.io"><img src="https://img.shields.io/badge/Visit%20My%20Website-faizanssdq.github.io-E2BD55?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=232326" alt="Visit My Website" height="42"></a>
</p>

Licensed under the [MIT License](LICENSE).
