<p align="center">
  <em>Quick links</em><br>
  <a href="#mesa-5i25---fpga-pci-card">MESA 5i25 PCI card</a> - <a href="#mesa-7i76---stepdir-and-io-daughtercard">MESA 7i76 breakout</a> - <a href="#stepper-motor-driver-board">Stepper motor driver</a> - <a href="#stepper-motors">Stepper motors</a> - <a href="#endstops">Endstops</a>
</p>

---

<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/Overview%20of%20electronics%20system.png"><img align="center" src="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/Overview%20of%20electronics%20system.png"></a>

## MESA 5i25 - FPGA PCI card

<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/MESA%205i25%20PCI%20card.png"><img align="right" width="200" height="121" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/MESA%205i25%20PCI%20card.png"></a>

The MESA 5i25 is a high-performance expansion card inside of the host machine PC that is specially designed to provide the computing power needed to efficiently and quickly calculate the complex coordinated movement trajectories (including acceleration profiles, look-ahead planning, and more) of all of the motors. These trajectories are chopped up into very fast "step" and "dir" signals for each motor, which are all output in real-time through the 5i25's DB25 parallel port.

### Features
* Supports up to 5 channels of step/dir outputs
* Provides 34 I/O pins (17 per connector)
* All I/O pins are 5V tolerant, with pull-up resistors
* Includes firmware modules such as:
  * Hardware step generation
  * Quadrature encoder counting
  * PWM generation
  * Digital I/O

### Useful links
* [Visit the product page](http://store.mesanet.com/index.php?route=product/product&product_id=55)
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/MESA%205i25%20manual.pdf) from _/docs/electronics_
* [Download the support software](https://github.com/jasonwebb/tc-maker-4x4-router/raw/master/software/electronics/MESA%205i25%20-%20support%20software.zip) from _/software/electronics_

---

## MESA 7i76 - step/dir and I/O daughtercard

<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/MESA%207i76%20daughtercard.png"><img align="right" width="200" height="150" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/MESA%207i76%20daughtercard.png"></a>

The MESA 7i76 is designed to be a kind of breakout board for the MESA 5i25 (or similar) PCI card, essentially allowing for easier access to the pins its DB25 parallel port. 

Nearly all of the DB25's pins are broken out directly to screw terminals for easy access to step/dir signals for all motors, as well as spindle encoder inputs. All other screw terminals connect to an additional microcontroller on the 7i76 whose purpose is to handle additional I/O and pass along data to the 5i25 via the DB25's Smart Serial interface.

### Features
* Supports up to 5 stepper motors.
* Isolated analog spindle control, with a spindle encoder interface.
* Supports up to 48 isolated general I/O pins for use with limit switches, control panel inputs, coolant control, and tool changer control outputs.
* On-board RS-422 interface available for additional expansion for a serial I/O daughtercard.

### Overview of connectors
* **TB1** is for supplying the board with external power. See page 10 of the manual for details.
* **TB2** provides access to step/dir signals for 4 motors, with +5V and GND for each. See page 5 of the manual for details.
* **TB3** provides access to step/dir signals for the 5th motor, along with spindle encoder inputs and an RS-422 serial interface for expansion. See page 6 of the manual for details.
* **TB4** provides access to isolated analog output and control signals for the spindle. See page 7 of the manual for details.
* **TB5** and **TB6** provide access to a total of 48 general purpose I/O pins for use with endstops, relays, lighting and more. See page 8 of the manual for details.

### Implementation notes
[TODO create a diagram of 7i76 with pins we are using]

1. [TODO power supply rating and input pins]
2. [TODO endstop pin mapping]
3. [TODO spindle pin mapping]
4. [TODO AC relays and other I/O pins]

### Useful links
* [Visit the product page](http://store.mesanet.com/index.php?route=product/product&product_id=119)
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/MESA%207i76%20manual.pdf) from _/docs/electronics_

---

## Stepper motor driver board
The machine uses a **HobbyCNC PRO Rev1 Chopper Driver Board** to efficiently control the stepper motors. This board takes as inputs two logic-level (5V) signals per motor - one to tell the appropriate motor driver to "**step**", and one to tell it what direction ("**dir**") to step in (clockwise or counter-clockwise). 

Whereas it is the job of the 5i25 PCI card inside of the PC to generate these low voltage signals, and the 7i76 daughtercard's job to distribute and pass along these signals, it is the job of the chopper driver board to translate these signals into high voltage, high current signals to turn the motors.

> **NOTE:** The Rev1 version of this board is no longer being manufactured, and documentation is scarce. Be prepared to do some sleuthing if you need additional insight beyond what is provided here!

### Features
* [DC chopper drive](https://en.wikipedia.org/wiki/Chopper_(electronics)) control of up to 4 unipolar steppers.
* Accepts step/dir signals for direct control of motors.
* Accepts 5, 6, or 8 wire stepper motors. 4 wire motors are not compatible.
* Adjusts current to 50% when idle for 10 seconds (time delay is adjustable).
* On-board connectors for endstops come with built-in 10k pull-ups.

### Specifications
* **Current ratings** (individually adjustable)
  * Maximum = 3.0A per phase
  * Minimum = 500mA per phase
* **Microstepping** = 1/1, 1/2, 1/4, 1/8, and 1/16

### Useful links
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/HobbyCNC%20PRO%20Rev1%20Chopper%20Driver%20Board%20Kit.pdf) from _/docs/electronics_

### Enclosure

<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/Pactec%20DM-4%20enclosure.jpg"><img width="150" height="89" align="right" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Pactec%20DM-4%20enclosure.jpg"></a>

The stepper driver board is housed in a [Pactec DM-4 enclosure](https://www.pactecenclosures.com/product-detail.php?productid=75&seriesid=46&classid=26) with a custom design handcut into the [front](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20driver%20case%20-%20panel%20design%20-%20front.jpg) and [back](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20driver%20case%20-%20panel%20design%20-%20back.jpg) panels. These designs are available in the _media/electronics_ folder of the repo.

---

## Stepper motors
<a href="hhttps://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/Stepper%20motor%20-%2023-305-DS8A.jpg"><img align="right" width="200" height="150" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20motor%20-%2023-305-DS8A.jpg"></a>

A total of four identical stepper motors are used to move various parts of the machine around. These NEMA 23 motors are the most powerful ones offered by HobbyCNC, and should be more than capable of providing the power needed to cut through some fairly tough materials.

Whereas the X axis and the Z axis each have dedicated stepper motors, the Y axis shares two motors for more even movement of the gantry (so long as the rails and gantry are perfectly parallel). 

### Specifications
* **Model** = 23-305-DS8A
* **Size** = NEMA 23
* **Torque rating**
  * 305 oz-in bipolar (this is how we've wired them up)
  * 425 oz-in unipolar
* **Voltage** = 4.2V
* **Current rating** (per phase)
  * 2.12A bipolar
  * 3.0A unipolar
* **Steps per revolution** = 200
* **Shaft diameter** = 1/4"

### Wiring to DB15 connectors
_[TODO: map wire colors to DB15 pin numbers]_

* Red - A
* Yellow - !A
* Blue - C
* Black - !C
* White - B
* Orange - !B
* Brown - D
* Green - !D

### Useful links
* [Visit the product page](https://hobbycnc.com/product/305-oz-in-stepper-motor-copy/)
* [Download the datasheet](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/Stepper%20motor%20(23-305-DS8A)%20datasheet.pdf) from _/docs/electronics_
* Visit the ["Mechanical" page](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mechanical-system) to read about how the motors work with the kinematics system

---

## Endstops
<a href="https://raw.githubusercontent.com/jasonwebb/tc-maker-4x4-router/master/media/electronics/MIcroswitch.jpg"><img align="right" width="200" height="157" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/MIcroswitch.jpg"></a>

Endstops are mechanical switches that are rigidly mounted at the extreme ends of all linear motion rails such that the control hardware and software can accurately sense when it needs to stop, even if the current command is telling it to continue. This is necessary for the safe operation of the machine, especially with new users, large designs and/or high speeds.

Endstops also enable us to "home" the machine, which makes sure that the physical position of the machine in space matches the position that the host software believes it to be at. 

* **X axis** uses two endstops - one for min and one for max.
* **Y axis** uses four endstops - two per side for both min and max. 
  * Both of the min endstops are wired up in series such that the control board (MESA 7i76) only sees a change in signal when _both_ of the switches are actuated, thus indicating that both ends of the gantry are moving in sync. The max endstops are wired up the same way.
* **Z axis** uses one endstop for the min position only.

### Wiring to 1/8" mono audio cables
_[TODO: map NC/NO/GND terminals to audio jack terminals]_

* NC/NO wire
* GND wire

### Useful links
* Visit the ["Mechanical" page](https://github.com/jasonwebb/tc-maker-4x4-router/wiki/Mechanical-system) to read about how and where the endstops are mounted