<div align="center">

# Architecture Overview

</div>

---

## The Big Picture

PulsePhone's big picture is a modular phone with complete freedom, and well-documented design to encourage people to
modify and tinker with it.

<p align="center">
  <img src="" width="600"/>
</p>

---

## Diagram

<img style="width:100%;height:auto" alt="Untitled_2026-03-08_14-37-37" src="https://github.com/user-attachments/assets/56d5509f-c92d-448c-afb4-f55de15cc331" />

---
## System-on-Module Choice

### Why the NXP MCM-iMX93?

I chose the NXP MCM-iMX93 SoM because it seemed like the best fit for PulsePhone. It has everything I needed built in: MIPI-DSI, CSI-2, and dual Cortex-A55 cores running at up to 1.7GHz, which are more than capable of running Linux and a lightweight UI. It's not a powerhouse by smartphone standards, but that's not what PulsePhone needs. It's efficient, well-suited for embedded Linux, and has a small enough footprint to work within the size constraints of the project.

### Why an SoM?

An SoM (System on Module) is best for PulsePhone since it prevents lots of hassle that comes with routing a SoC on a board.
DDR traces are a mess to route and require multiple layers, which makes production costs **VERY** expensive. It also lets me
focus on the main features of PulsePhone instead of demanding SoC design.

---

## MBI-LITE Interconnect

### What is it?
A standard that very **loosely** details requirements for module connectors. It doesn't lay out very strict requirements, just a recommendation so modders and contributors have a standard to go off. The only thing it demands is very good **documentation**.

### Supported Protocols
| Protocol | Use Case |
|----------|----------|
| I²C      |Basic control and configuration|
| SPI      |short-distance data transfer for peripherals|
| UART     |debugging, GPS, and Bluetooth|
| GPIO     |General Purpose I/O|

---

## Display Subsystem

### MIPI-DSI
MIPI-DSI was chosen due to it's simplicity and wide support for displays. The display module acts as an adapter from
the SoM's DSI to any display's connector.

### Hardware Abstraction
This display system makes the display compatibility manufacturer-agnostic, since it allows that only the module needs to be
adapted to a manufacturers pin-out instead of the whole main/mother board.

---

## Power System

For the power system I chose to keep it simple for the first revision, since I'm just trying to get the phone to turn on. The TP4056 has its cons as a linear charger, that comes with less efficiency and dissipating the voltage difference as heat, but it gets the job done for simple testing. PulsePhone uses 2 ICs to manage voltage output (a buck converter, and a regulator) for 3.3V and 5V outputs.

PulsePhone currently uses a centralized power system where all boosting and regulating happens on the main board, this has may have slight issues with noise, but smoothing capacitors are used to mitigate it.

---

## What's excluded (Rev 1)

WiFi and Bluetooth are **not** included in the first revision for PulsePhone, since it delays development time for just simply getting a boot. The circuitry and design that comes with radio signals is very complicated, and will just get in the way of more **crucial** module development.

> WiFi and Bluetooth are planned for the second revision (Rev 2) once Rev 1 boots, and works fine.