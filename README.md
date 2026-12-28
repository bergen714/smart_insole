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
flowchart TD
    A["8 FSR sensors"] --> B["Voltage dividers and RC filters"]
    B --> C["ADS7828 ADC"]
    C -->|I2C| D["XIAO ESP32-S3"]
    D -->|PWM| E["2x DRV8835 motor drivers"]
    E --> F["4 vibration motors"]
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

The data acquisition can also be turned on and off based on the enable signal coming from the MCU. The transistor is an NMOS transistor, so when it receives an ON/1 signal, the transistor will connect the 10k resistors of all the channels to GND.

The R19 100k resistor is a pull-down resistor to avoid uncertain states, which makes the default state **OFF** by connecting to GND. It stops the MOSFET from floating.

### 2. ADC and Microcontroller

<p align="center">
  <img src="screenshots/adc_mcu_schematic.png" alt="Schematic of the ADC and the XIAO ESP32-S3 microcontroller" width="900">
</p>

#### ADC reference

After filtering the voltage readings from each channel, we feed them to the analog-to-digital converter (ADC) to digitize them. We power the logic in the ADC IC with 3.3V. The **REF** pin on the ADC sets the IC's measurement scale. The ADC has an optional internal 2.5V reference. However, since our sampling range goes up to 3.3V, we connect the REF pin to 3.3V instead. The **COM** pin is connected to GND, so each channel's reading is measured with respect to ground.

$$\text{reading} = \frac{V_{channel} - V_{com}}{V_{ref}} \cdot 4096$$

#### I2C communication

The ADC and the MCU use I2C to transfer data. At first, I planned to use 16 channels, which required 2 ADCs. To make that work, I assigned the ICs two different addresses, **00** and **01**, using pins A1 and A0.

In I2C communication, the lines can only be pulled down during data transfer, so to avoid uncertain states, pull-up resistors pull the lines to 3.3V.

- **SCL** carries the clock signal from the MCU, which sets the timing of the data transfer.
- **SDA** carries the address of the chip that the MCU is going to sample from, and then the data between the ADC and the MCU. In this case, there is only one possibility: the ADC with address 00 (0x48 in full).

#### Microcontroller

The MCU is connected to **2 motor driver chips**, which drive 4 motors in total. It sends signals to the drivers based on the ADC output. The MCU also supplies the 3.3V source that powers the logic of the other ICs on the circuit. Finally, it controls the data acquisition logic covered in the sensors section above with the **D9/GPIO8** pin.
