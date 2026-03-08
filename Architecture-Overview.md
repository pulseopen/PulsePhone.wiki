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

## System-on-Module Choice

### Why the NXP MCM-iMX93?

I chose the NXP MCM-iMX93 SoM because it seemed like the best fit for PulsePhone. It has everything I needed built in: MIPI-DSI, CSI-2, and dual Cortex-A55 cores running at up to 1.7GHz, which are more than capable of running Linux and a lightweight UI. It's not a powerhouse by smartphone standards, but that's not what PulsePhone needs. It's efficient, well-suited for embedded Linux, and has a small enough footprint to work within the size constraints of the project.

### Why a SoM at all?
<!-- DDR4 routing complexity, layer count, etc. What problem does the SoM solve? -->

---

## MBI-LITE Interconnect

### What is it?
<!-- One paragraph. Custom standard, DF40 connectors, what problem it solves. -->

### Supported Protocols
| Protocol | Use Case |
|----------|----------|
| I²C      |          |
| SPI      |          |
| UART     |          |
| GPIO     |          |

---

## Display Subsystem

### MIPI DSI
<!-- Why MIPI DSI? What does the adapter board approach give you? -->

### Hardware Abstraction
<!-- Why the adapter board makes the design manufacturer-agnostic -->

---

## Power System
<!-- TP4056 charger, XL1509 buck converter, battery system. Key decisions. -->

---

## What's deliberately excluded (Rev 1)
<!-- WiFi, Bluetooth — why you left them out and what Rev 2 looks like -->