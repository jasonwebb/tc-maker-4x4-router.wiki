## Machine overview

| Specification | Value |
|:---           |:---   |
| **Bed size** (X/Y) | 48" x 48" (theoretical).  <br>_Usable size needs to be verified._ |
| **Height** (Z) | _Needs to be tested and verified._ |
| **[Spindle rating](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#spindle)** | 2.2 kW |
| **[Max spindle speed](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#spindle)** | 24,000 RPM |
| **Max travel speed** (non-cutting) | _Impossible to know, but would be good to publicly record a "known safe" travel speed for rapids to avoid mishaps due to assumptions._ |
| **[Host software](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Software)** | LinuxCNC 2.7.8 running on Debian 7.9 |
| **[Electronics platform](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-system)** | MESA [5i25](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-system#mesa-5i25---fpga-pci-card) + [7i76](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-system#mesa-7i76---stepdir-and-io-daughtercard), with [HobbyCNC Chopper Driver (rev1)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-system#stepper-motor-driver-board) |
| **[Stepper motors](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-system#stepper-motors)** | Bipolar NEMA 23s with 305 oz-in of torque |
| **Dual Y axis motors** | Yes |


## Overview of wiki sections
| Section | Topics covered |
|:---     |:---            |
| [Electronics system](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-system) | Controller board, breakout board(s), stepper motors, endstops, cabling/wiring schemas, interconnects, and more. |
| [Host machine (PC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Host-machine-(PC)) | Login information, PC hardware specifications, operating system and introduction to host software. |
| [Mechanical system](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mechanical-system) | Kinematics system, bearings, leadscrews, table, gantry and more. |
| [Mobile control station](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mobile-control-station) | Wooden box being built to securely house all of the "brains" (and some of the "guts") of the CNC, including the PC, driver boards, coolant pump (and reservoir). |
| [Spindle, VFD, and coolant system](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system) | Spindle specifications, VFD information, coolant pump, tubing, wiring, and more. |
| [Wishlist and future upgrades](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Wishlist-and-future-upgrades) | |