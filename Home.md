## Machine overview

| Specification | Value |
|:---           |:---   |
| **Bed size** (X/Y) | 48" x 48" (theoretical).  <br>_Usable size needs to be verified._ |
| **Height** (Z) | _Needs to be tested and verified._ |
| **[Spindle rating](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#spindle)** | 2.2 kW |
| **[Max spindle speed](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#spindle)** | 24,000 RPM |
| **Max travel speed** (non-cutting) | _Impossible to know, but would be good to publicly record a "known safe" travel speed for rapids to avoid mishaps due to assumptions._ |
| **Host software** | [LinuxCNC 2.7.8 running on Debian 7.9](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Using-LinuxCNC) |
| **Electronic platforms** | _For LinuxCNC workflow_ <br>MESA [5i25](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)#mesa-5i25---fpga-pci-card) + [7i76](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)#mesa-7i76---stepdir-and-io-daughtercard), with [HobbyCNC Chopper Driver (rev1)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)#stepper-motor-driver-board)|
| **[Stepper motors](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electromechanical#stepper-motors)** | Bipolar NEMA 23s with 305 oz-in of torque |
| **Dual Y axis motors** | Yes |
  
<br>
  
## Overview of wiki sections

### Fundamentals

| Section | Topics covered |
|:---     |:---            |
| [Electromechanical](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electromechanical) | Specifications, wiring schemas, and mounting solutions for stepper motors and endstops. |
| [Mechanical system](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mechanical-system) | Kinematics system, bearings, leadscrews, table, gantry and more. |
| [Spindle, VFD, and coolant system](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system) | Spindle specifications, VFD information, coolant pump, tubing, wiring, and more. |
| [Future upgrades](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Wishlist-and-future-upgrades) | Planned and proposed upgrades for the machine. |

### Specific to LinuxCNC workflow

| Section | Topics covered |
|:---     |:---            |
| [Electronics control system (LinuxCNC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)) | Controller board, breakout board(s), and HobbyCNC stepper motor driver |
| [Host machine (PC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Host-machine-(PC)) | Login information, PC hardware specifications, operating system and introduction to host software. |
| [Mobile control station (LinuxCNC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mobile-control-station-(LinuxCNC)) | Wooden box being built to securely house all of the "brains" (and some of the "guts") of the CNC, including the PC, driver boards, coolant pump (and reservoir). |
| [Using LinuxCNC](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Using-LinuxCNC) | A guide to using the software loaded on the host machine PC that allows for direct operation of CNC machine. |