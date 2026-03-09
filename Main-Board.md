<div align="center">

# Main Board

</div>

---

## Overview

The main board ties together the whole project. It doesn't do anything by itself, but everything connects to it. It handles power distribution, high/low speed signals, and audio processing. The main board is what makes or breaks PulsePhone, it's like the motherboard of a desktop PC.

---

## Compute - NXP MCM-iMX93 SoM

PulsePhone runs on the NXP MCM-iMX93 SoM, chosen for it's affordability, peripherals, and form factor. It handles all the data, runs the OS, and handles all module communication.

### Key peripherals in use
| Peripheral | Used For |
|---|---|
| MIPI-DSI |Sends video data to the display |
| MIPI-CSI |Receives data from the camera sensor |
| UART |Serial Data |
| I2C |Basic control and configuration |

---

## Power System

### Battery Charging - TP4056
The TP4056 is the battery charger. It was chosen for cost and simplicity. The plan is to keep it for Rev 1 and switch it out for a more efficient and better all-in-one PMIC (handles all voltage regulation), since the goal is to simply get a boot.

### Voltage Regulation
PulsePhone uses buck converters and DC-DC boost ICs to manage different voltages. It isn't the best for efficiency, but was chosen for cost reduction. Again this will later be swapped out for an efficient PMIC like the **PF3000**.

---

## Display Interface

### MIPI-DSI
The main board routes MIPI-DSI traces from the SoM to the DF40C connector. The differential lines are sensitive to noise so impedance is very controlled on them.

### MBI-LITE Connector
The DF40C connector is used for its slim profile, and mechanical stability (with affordability as a plus). The MBI-LITE specification
ties the project together by allowing for a standardized but still **customizable** pin configuration for the DF40C connectors. It requires detailed documentation to mitigate any issues that could be caused by a less strict specification.

---

## Debug Access

| Interface | Purpose |
|---|---|
| UART header | Watching boot process closely and catching any errors |
| Power test points | Used to monitor power noise and voltage|
| DSI test points | Used to test DSI differential pairs for signal coupling and noise |

---

## Known Issues & Rev 1 Risks

| Risk | Mitigation |
|---|---|
| Power System instability|Closely watching power through instruments|
| Broken Ground Plane | Close monitoring to see if it is necessary to change PCB stack-up |

---

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Display Module](Display-Module)
- [MBI-LITE Spec](MBI-LITE-Spec)
- [Bringup Guide](Bringup-Guide)