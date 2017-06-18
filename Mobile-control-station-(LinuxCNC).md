<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/mobile-control-station-linuxcnc/mobile-control-station-layout.png"><img src="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/mobile-control-station-linuxcnc/mobile-control-station-layout.png" /></a>

The mobile control station contains all of the electronics and hardware necessary to run the CNC machine, all while keeping the contents clean and cool with active filtration and ventilation. It contains the following:

* [PC running LinuxCNC](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Host-machine-(PC))
* [Coolant pump immersed in 5 gallon bucket of coolant](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#coolant-system)
* [MESA 7i76 breakout board](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)#mesa-7i76---stepdir-and-io-daughtercard)
* [Stepper motor drivers](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)#stepper-motor-driver-board)
* [VFD](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#vfd)
* [AC relays allowing for software control of dust collector, spindle power and coolant pump](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electronics-control-system-(LinuxCNC)#ac-relays)
  
<br>
  
## Interconnect panel
<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/mobile-control-station-linuxcnc/interconnect-panel.png"><img src="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/mobile-control-station-linuxcnc/interconnect-panel.png" /></a>

For the control station to be truly mobile, every connection to external components like the stepper motors, endstops and spindle are broken out to various panels and outlets for easy plugging and unplugging.

* [Stepper motor wiring schema](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electromechanical#wiring-schema-for-db9-connectors)
* [Endstop wiring schema](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Electromechanical#wiring-schema-for-18-mono-audio-cables)
* [Spindle wiring schema](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Spindle,-VFD,-and-coolant-system#wiring-schema-to-3-pin-xlr-cable)