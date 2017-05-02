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

### Additional links
* [Visit the product page](https://hobbycnc.com/product/305-oz-in-stepper-motor-copy/)
* [Download the datasheet](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/Stepper%20motor%20(23-305-DS8A)%20datasheet.pdf)

---

## Stepper driver board
* **Make/model** = HobbyCNC PRO Rev1 Chopper Driver Board
* Was case repurposed, or did it come with board?
* Any non-standard customization or hacking?

### Additional links
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/HobbyCNC%20PRO%20Rev1%20Chopper%20Driver%20Board%20Kit.pdf)

---

<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-7i76-daughtercard.jpg"><img align="right" width="200" height="150" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-7i76-daughtercard.jpg"></a>

## MESA 7i76 - step/dir and I/O daughtercard

* [Visit the product page](http://store.mesanet.com/index.php?route=product/product&product_id=119)
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/mesa-5i25-manual.pdf)

---

<a href="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-5i25-pci-card.png"><img align="right" width="200" height="121" src="https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/media/electronics/mesa-5i25-pci-card.png"></a>

## MESA 5i25 - FPGA PCI card

* [Visit the product page](http://store.mesanet.com/index.php?route=product/product&product_id=55)
* [Download the manual](https://github.com/jasonwebb/tc-maker-4x4-router/blob/master/docs/electronics/mesa-7i76-manual.pdf)

---

## Endstops