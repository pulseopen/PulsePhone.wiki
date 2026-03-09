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
<!-- How does the main board expose DSI to the display module? -->

### MBI-LITE Connector
<!-- How does the DF40 connector fit in? What signals does it carry to the display module? -->

---

## Debug Access

<!-- Why is this critical for Rev 1 bringup? What headers/test points are exposed? -->

| Interface | Purpose |
|---|---|
| UART header | |
| Power test points | |

---

## Known Issues & Rev 1 Risks

<!-- Be honest here. What might not work? What are you watching closely during bringup?
     This shows engineering maturity, not weakness. -->

| Risk | Mitigation |
|---|---|
| | |

---

## Rev 1 Bringup Checklist

- [ ] 
- [ ] 
- [ ] 

---

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Display Module](Display-Module)
- [MBI-LITE Spec](MBI-LITE-Spec)
- [Bringup Guide](Bringup-Guide)