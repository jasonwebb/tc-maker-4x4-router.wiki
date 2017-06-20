> **DISCLAIMER!** This section is highly opinionated and up for discussion. Think of it as a heap of possibilities that we all need to work through together to what works best for everyone!

## Electronics

#### 1. Upgrade to more powerful NEMA 34 stepper motors
Allows for faster rapids and cuts, as well as the potential ability to cut harder materials such as aluminum.

#### 2. Swap out MESA 7i76/5i25 setup with a more modern solution
A TinyG or grbl-based board with external high-power drivers would allow for a much more simplified workflow, especially in regard to the operation and setup of the machine itself (homing, jogging, running jobs, etc). It would also provide far better acceleration profiles and path planning, thus reducing wear on the machine while improving speeds. 

By handling all trajectory planning on a dedicated board we can eliminate the old-school parallel port and 5i25 and 7i76 boards and instead control the machine over USB and/or the internet using much more ubiquitous hardware, such as a web-connected laptop or Raspberry Pi.

Right now I'm thinking of the following setup:

| Part | Qty | Cost | Source |
|:--- |:--- |:--- |:---
| Arduino Uno running Grbl 1.1 | 1 | $10.99 | [Amazon](https://smile.amazon.com/Elegoo-ATmega328P-ATMEGA16U2-Compatible-Arduino/dp/B01EWOE0UU/) |
| Screw terminal shield for Arduino for simpler wiring | 1 | $6.99 | [Amazon](https://smile.amazon.com/Phantom-YoYo-compatible-Prototyping-Boardproto/dp/B00ENEXREA/ref=sr_1_13?ie=UTF8&qid=1497989413&sr=8-13&keywords=screw+shield+arduino) |
| TB6600 stepper motor drivers | 4 | $43.99 | [eBay](http://www.ebay.com/itm/5PCS-CNC-Single-Axis-4A-TB6600-2-4-Phase-Hybrid-Stepper-Motor-Drivers-Controller-/152454930223?hash=item237f059f2f:g:Jo4AAOSwB-1YrUm8) |
| 24V @ 15A power supply | 1 | $20.49 | [Amazon](https://smile.amazon.com/NEWSTYLE-Universal-Regulated-Switching-Computer/dp/B01CS5G8J6/ref=sr_1_3?ie=UTF8&qid=1497989278&sr=8-3&keywords=24v+15a+power+supply) |
  
<br>
  
## Host machine (PC)

#### 1. Upgrade OS to latest compatible version of Ubuntu
Ubuntu has a much stronger user community than Debian, and would be easier to learn and operate for non-Linux users. 

#### 2. Upgrade or replace PC hardware (especially RAM and GPU)
Using only 2GB of RAM with an integrated graphics chipset severely limits our ability to work with larger G-code files, especially ones with complex 3D toolpaths. I recommend a custom, purpose-built machine with:
1. At least 8GB of RAM
2. A mid-range dedicated GPU
3. A decent enough CPU to keep up with heavy user interactions and G-code parsing.

It may be possible to upgrade the machine we currently have to accommodate these specs. Must investigate further.
  
<br>
  
## Mechanics

#### 1. Replace angle iron ways with hardened steel ways
Our current V-wheels are made of hardened steel and therefore have a tendency to "mushroom" the edges of the angle irons we have. The simple solution is to install harder ways (at least as hard as the v-wheels), but re-calibration labor must be considered.

#### 2. Rebuild or replace gantry carriages

The current gantry carriages are built out of MDF, and exhibit significant signs of wear (reamed bolt holes, bent walls, etc). Once the machine is working, let's look into cutting identical parts out of aluminum.