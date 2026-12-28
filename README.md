# Introduction

This project aims to design a PCB for smart insoles that provide vibration feedback based on sensory input from the user's steps. The PCB design is in KiCad
is complete, and the next steps are to assemble the board and write the microcontroller firmware.

# Schematic Explained

## 1. The Sensors and the FPC Connector.

<img width="1875" height="1023" alt="connector_and_sensors_schematic" src="https://github.com/user-attachments/assets/df2b0d39-1a26-47a6-b87e-c56b4aa37b61" />


In this project, I'm planning to use 8 FSR sensors for pressure measurement. We want the vibration motors to vibrate more as the FSRs detect more pressure.
For this, I created a voltage divider with additional resistors on the board. The voltage each channel receives is given by the equation;

V_c = (Rx/(R_fsr+Rx)) * V, where V is 3.3V. The greater the pressure, the smaller R_fsr, and the higher V_c.

On each channel, a 10 nF capacitor was used before feeding the voltage into the ADC channels to attenuate high-frequency noise from the voltage reading (low-pass).
It holds the voltage steady while the ADC samples it.

The cutoff frequency is given by;

w_c = 1/RC
so in normal frequency;
f = 1/(2*pi*R*C)

which gives 1.6kHz with our 10kohm resistor and 10nF capacitors.

The data acquisition can also be turned on and off based on the enable signal coming from the MCU. The transistor is an NMOS transistor, so when it receives
an ON/1 signal, the transistor will short the GND and the rest of the channels. The R19 100k resistors is a pull down resistor to avoid uncertain states, which makes
the default state OFF by connecting to GND. It stops the MOFSET from floating.
