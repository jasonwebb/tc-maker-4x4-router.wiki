## Machine overview

| Specification | Value |
|:---           |:---   |
| **Bed size** (X/Y) | 48 x 48" <br>_Usable size needs to be verified._ |
| **Height** (Z) | _Needs to be tested and verified._ |
| **[Spindle rating](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#spindle)** | 2.2 kW |
| **[Max spindle speed](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#spindle)** | 24,000 RPM |
| **Collet size** | ER20 |
| **Max feedrate** (non-cutting) | About 200 IPM tried so far. <br>_Impossible to know, but would be good to publicly record a "known safe" travel speed for rapids to avoid mishaps due to assumptions._ |
| **Host software** | _For LinuxCNC workflow_ <br>[LinuxCNC 2.7.8 running on Debian 7.9](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Using-LinuxCNC) |
| **Electronic platforms** | _For LinuxCNC workflow_ <br>MESA [5i25](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronic-control-system-(LinuxCNC)#mesa-5i25---fpga-pci-card) + [7i76](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronic-control-system-(LinuxCNC)#mesa-7i76---stepdir-and-io-daughtercard), with [HobbyCNC Chopper Driver (rev1)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronic-control-system-(LinuxCNC)#stepper-motor-driver-board)|
| **[Stepper motors](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electromechanical#stepper-motors)** | Bipolar NEMA 23s with 425 oz-in of torque |
| **Dual Y axis motors** | Yes |
  
<br>
  
## Core systems

| Section | Topics covered |
|:---     |:---            |
| [Electromechanical](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electromechanical) | Specifications, wiring schemas, and mounting solutions for stepper motors and endstops. |
| [Mechanical](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mechanical) | Kinematics system, leadscrews, spoilboard, gantry and more. |
| [Spindle, VFD, and coolant system](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system) | Spindle specifications, VFD information, coolant pump, tubing, wiring, and more. |
| [Future upgrades](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Wishlist-and-future-upgrades) | Planned and proposed upgrades for the machine. |
  
<br>
  
## Systems specific to LinuxCNC workflow

| Section | Topics covered |
|:---     |:---            |
| [Electronic control system (LinuxCNC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronic-control-system-(LinuxCNC)) | Controller board, breakout board(s), and HobbyCNC stepper motor driver |
| [Host machine (PC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Host-machine-(PC)) | Login information, PC hardware specifications, operating system and introduction to host software. |
| [Mobile control station (LinuxCNC)](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mobile-control-station-(LinuxCNC)) | 2x2x2' wooden box built to securely house all of the LinuxCNC-related "brains" (and some of the "guts") of the CNC, including the PC, driver boards, and coolant pump (and reservoir). |
  
<br>
  
## Using the machine

| Section | Topics covered |
|:---     |:---            |
| [CAD/CAM workflow notes](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/CAD-and-CAM-workflow-notes) | General information about CAD and CAM packages, with important specific notes on speeds and feeds and preparing designs for LinuxCNC |
| [End mills overview and usage](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/end-mills-overview-and-usage) | High-level overview of end mill characteristics, with recommendations for which end mills to use for different materials and strategies. |
| [Running a job (#1): machine setup and checks](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Running-a-job-(%231):-machine-setup-and-checks) | How to make sure the machine is ready to use. Includes basic preventative maintenance and making sure that the mobile control station is all connected and powered up. |
| [Running a job (#2): securing workpieces to the spoilboard](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Running-a-job-(%232):-securing-workpieces-to-the-spoilboard) | Methods for properly (and improperly) attaching workpieces to the spoilboard. |
| [Running a job (#3): loading, preparing and running Gcode with LinuxCNC](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Running-a-job-(%233):-loading,-preparing-and-running-Gcode-with-LinuxCNC) | How to operate the host machine software in order to interact with the machine. Manual positioning using jogging, loading and running G-code, and more. |