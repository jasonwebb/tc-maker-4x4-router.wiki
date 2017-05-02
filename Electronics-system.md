<p align="center">
  <em>Quick links</em><br>
  <a href="#stepper-motors">Stepper motors</a> - <a href="#stepper-motor-driver-board">Stepper motor driver</a> - <a href="#mesa-7i76---stepdir-and-io-daughtercard">MESA 7i76 board</a> - <a href="#mesa-5i25---fpga-pci-card">MESA 5i25 PCI card</a> - <a href="#endstops">Endstops</a>
</p>


{high level schematic of electronics sub-systems and their relationships}

## Stepper motors
<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20motor%20-%2023-305-DS8A.jpg"><img align="right" width="200" height="150" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20motor%20-%2023-305-DS8A.jpg"></a>

A total of of four identical stepper motors are used to move various parts of the machine around. These NEMA 23 motors are the most powerful ones offered by HobbyCNC, and should be more than capable of providing the power needed to cut through some fairly tough materials.

Whereas the X axis and the Z axis each have dedicated stepper motors, the Y axis shares two motors for more even movement of the gantry (so long as the rails and gantry are perfectly parallel). 

### Specifications
* **Model** = 23-305-DS8A
* **Size** = NEMA 23
* **Torque rating**
  * 305 oz-in unipolar
  * 425 oz-in bipolar
* **Voltage** = 4.2V
* **Steps per revolution** = 200
* **Shaft diameter** = 1/4"

### Useful links
* [Visit the product page](https://hobbycnc.com/product/305-oz-in-stepper-motor-copy/)
* [Download the datasheet](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/Stepper%20motor%20(23-305-DS8A)%20datasheet.pdf)

---

## Stepper motor driver board
* **Make/model** = HobbyCNC PRO Rev1 Chopper Driver Board (no longer manufactured)
* Any non-standard customization or hacking?

### Useful links
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/HobbyCNC%20PRO%20Rev1%20Chopper%20Driver%20Board%20Kit.pdf) from /docs/electronics

### Enclosure

<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Pactec%20DM-4%20enclosure.jpg"><img width="150" height="89" align="right" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Pactec%20DM-4%20enclosure.jpg"></a>

The stepper driver board is housed in a [Pactec DM-4 enclosure](https://www.pactecenclosures.com/product-detail.php?productid=75&seriesid=46&classid=26) with a custom design handcut into the [front](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20driver%20case%20-%20panel%20design%20-%20front.jpg) and [back](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/Stepper%20driver%20case%20-%20panel%20design%20-%20back.jpg) panels. These designs are available in the _media/electronics_ folder of the repo.

---

## MESA 7i76 - step/dir and I/O daughtercard

<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-7i76-daughtercard.jpg"><img align="right" width="200" height="150" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-7i76-daughtercard.jpg"></a>

### Features
* Supports up to 5 stepper motors.
* Isolated analog spindle control, with a spindle encoder interface.
* Supports up to 48 isolated general I/O pins for use with limit switches, control panel inputs, coolant control, and tool changer control outputs.
* On-board RS-422 interface available for additional expansion for a serial I/O daughtercard.

### Useful links
* [Visit the product page](http://store.mesanet.com/index.php?route=product/product&product_id=119)
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/MESA%207i76%20manual.pdf) from /docs/electronics

---

## MESA 5i25 - FPGA PCI card

<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-5i25-pci-card.png"><img align="right" width="200" height="121" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-5i25-pci-card.png"></a>

### Features
* Provides 34 I/O pins (17 per connector)
* All I/O pins are 5V tolerant, with pull-up resistors
* Includes firmware modules such as:
  * Hardware step generation
  * Quadrature encoder counting
  * PWM generation
  * Digital I/O

### Useful links
* [Visit the product page](http://store.mesanet.com/index.php?route=product/product&product_id=55)
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/MESA%205i25%20manual.pdf) from /docs/electronics
* [Download the support software](https://github.com/jasonwebb/tc-maker-4x4-router/raw/master/software/electronics/MESA%205i25%20-%20support%20software.zip) from /software/electronics

---

## Endstops
<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/MIcroswitch.jpg"><img align="right" width="200" height="157" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/MIcroswitch.jpg"></a>

Endstops are mechanical switches that are rigidly mounted at the extreme ends of all linear motion rails such that the control hardware and software can accurately sense when it needs to stop, even if the current command is telling it to continue. This is necessary for the safe operation of the machine, especially with new users, large designs and/or high speeds.

Endstops also enable us to "home" the machine, which makes sure that the physical position of the machine in space matches the position that the host software believes it to be at. 

* **X axis** uses two endstops - one for min and one for max.
* **Y axis** uses four endstops - two per side for both min and max. Both of the min endstops are wired up in series such that the control board (MESA 7i76) only sees a change in signal when _both_ of the switches are actuated, thus indicating that both ends of the gantry are moving in sync. The max endstops are wired up the same way.
* **Z axis** uses one endstop for the min position only.

### Wiring
[TODO - Describe how switches are wired (NC or NO)]

### Useful links
* {link to Mechanical wiki page section about endstops}