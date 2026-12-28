<h1 align="center">Smart Insole PCB</h1>

<p align="center">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white">
  <img alt="Status: PCB design complete" src="https://img.shields.io/badge/status-PCB_design_complete-2ea44f">
</p>

<p align="center">
  <img src="screenshots/pcb_layout.png" alt="PCB layout in KiCad" width="750">
</p>

## Introduction

This project aims to design a PCB for smart insoles that provide vibration feedback based on sensory input from the user's steps. The PCB design in KiCad is complete, and the next steps are to assemble the board and write the microcontroller firmware.

```mermaid
flowchart LR
    A["8 FSR sensors"] --> B["Voltage dividers<br/>and RC filters"]
    B --> C["ADS7828<br/>ADC"]
    C -->|I2C| D["XIAO<br/>ESP32-S3"]
    D -->|PWM| E["2x DRV8835<br/>motor drivers"]
    E --> F["4 vibration<br/>motors"]
```

### Project status

- [x] Schematic
- [x] PCB layout
- [ ] Board assembly
- [ ] Microcontroller firmware

### Main parts

| Part | Role |
|---|---|
| Seeed Studio XIAO ESP32-S3 | Microcontroller |
| ADS7828 | 8-channel ADC that reads the sensors over I2C |
| DRV8835 (x2) | Motor drivers, two motors each |
| AFA07-S10FCA-00 | 10-pin FPC connector for the sensor tail |
| AO3400A | Turns the sensor circuit on and off |
| AO3401A (x2) | Reverse-battery protection and motor power switch |

To view the design, open `smart_insole.kicad_pro` in KiCad 10.

## Schematic Explained

### 1. The Sensors and the FPC Connector

<p align="center">
  <img src="screenshots/connector_and_sensors_schematic.png" alt="Schematic of the sensor channels, FPC connector and sensor enable transistor" width="900">
</p>

#### Voltage divider

In this project, I'm planning to use **8 FSR sensors** for pressure measurement. We want the vibration motors to vibrate more as the FSRs detect more pressure. For this, I created a voltage divider with additional resistors on the board. The voltage each channel receives is given by the equation:

$$V_c = \frac{R_x}{R_{fsr} + R_x} \cdot V$$

where $V$ is 3.3 V. The greater the pressure, the smaller $R_{fsr}$, and the higher $V_c$.

#### Low-pass filter

On each channel, a **10 nF capacitor** was used before feeding the voltage into the ADC channels to attenuate high-frequency noise from the voltage reading (low-pass). It holds the voltage steady while the ADC samples it.

The cutoff frequency is given by:

$$\omega_c = \frac{1}{RC}$$

so in normal frequency:

$$f_c = \frac{1}{2\pi RC}$$

which gives **1.6 kHz** with our 10 kΩ resistors and 10 nF capacitors.

#### Sensor enable

The data acquisition can also be turned on and off based on the enable signal coming from the MCU. The transistor is an NMOS transistor, so when it receives an ON/1 signal, the transistor will short the GND and the rest of the channels.

The R19 100k resistor is a pull-down resistor to avoid uncertain states, which makes the default state **OFF** by connecting to GND. It stops the MOSFET from floating.
