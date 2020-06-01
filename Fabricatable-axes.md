These fabricatable axes are built up from individual [modules](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Modules) and come together to form a complete [machines](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Machine-family). We are in the middle of the development of a new generation of axes. We have identified four main axis types for different machine needs and fabrication equipment:

* [Rigid axis](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Fabricatable-axes#rigid-axis) – for fast fabrication of rigid machines like CNC mills
* [Flex axis](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Fabricatable-axes#flex-axis) – for fast fabrication of non contact machines light duty machines like 3D printers, pen plotters and laser cutters 
* [Bootstrap axis](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Fabricatable-axes#bootstrap-axis) – for making large machines without access to a large format CNC mill
* [Proper axis](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Fabricatable-axes#proper-axis) – for making machines suitable for industrial use

# Rigid axis
*Status: In use on Metal Humphrey, Wood Humphrey and Hurtig, pending design revision and parametric generator*

![Assembly](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/assembly.jpg)

CNC milled parts with self locating features form the axis and axis plate. 3D printed concentric bushings on bearing screws enables tuning. Direct drive rack and pinion with naughty [CNC friendly rack and pinion]. The rack is modular and CNC milled from high performance plastics like Polycarbonate or POM. The pinion is CNC milled from 12.7mm POM/Delrin or similar.

**Pros**
* Fast to fabrictae
* Can be made with a wide variety of sheet materials:  Plywood, MDF, POM, HPL, Aluminium etc.
* Modular rack, can be replaced/upgraded
* High degreee of DIY
* Medium to high postional accuracy
* Medium ridity
* No exotic hardware

**Cons**
* Requires large format CNC milling machine
* More vulnarbale to dust build-up than v-wheels and linear rails
* Many tuning points
* Tuning requires patience

### First tests aluminum version

The roller axis is a linear guide system that uses 12 ball bearings mounted on eccentrically adjustable spacers. 
This design is made from aluminium plate.

For a self adjusting roller axis made from plastic see Rake Reeds work [here](https://gitlab.cba.mit.edu/jakeread/rctgantries)

### Latest model files:
[Link to Fusion 360 model of the test axis](https://a360.co/2tS8lvi)

[Link to Step model of the test axis ](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/Roller_carriage_without_dust_protection%20v5.step)

### Test results

The test results were very promising.

![Load test](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/load-test.jpg)

[7 Videos of tests (on youtube)](https://www.youtube.com/watch?v=YntWIE5nQJg&list=PLKSI6XgWmHYbdBKBy4OpFnty4vu3g5wap)

### Pictures

![Iso](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/iso.JPG)

![Closeup](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/closeup.JPG)

![Back](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/back.JPG)

![end](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/end.JPG)

![Side](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/Side.JPG)

### Dust protection

The next step is to make a dust protection system. For this I am developing standardized 3D-printed parts. 14 of 36 of the rollers will have the same dust cover and the same viper holder will be used 4 times per axis. The remaining dust covers are work-in-progress.

[Video of a test of the viper block (youtube)](https://www.youtube.com/watch?v=KTSRfEKhfqE)

### Files

[Fusion 360 model of dust cover with cutter](https://a360.co/2KH44RR)

[Fusion 360 model of viper holder](https://a360.co/2KHZvXn)

[More info and a full working set of vipers and dust covers for Humprey v2](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc/humphrey_v2/3d_prints)

### Pictures

![Cover apart](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/apart-cover.jpg)

![Dust cover and test platform](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/assembled-cover-test.jpg)

The roller axis and dust cover system has successfully been installed on Humphrey v2! 

[All about Humhprey v2](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc#humphrey-v2)


[Just the vipers and dust covers](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc/humphrey_v2/3d_prints)

# Flex axis
*Status: Concept phase, early ideas*

Inspired by and based on the great work of Jake Read on [flexure based bearing mounting](https://gitlab.cba.mit.edu/jakeread/pgd)

Laser cut or CNC milled axis and axis plate parts with self locating features. Bearings and stepper motor are mounted directly to flexures on the axis plate. Direct drive rack and pinion with naughty [CNC friendly rack and pinion]. The rack is modular and made from the same material as the axis and axis plates. The pinion is 3D printed.

**Potential pros**
* No tuning needed
* Can be made with a laser cutter
* High postional accuracy
* Suitable gateway drug to machine building


**Potential cons**
* Requires high quality laser friendly plywood or POM/Delrin sheets for laser cut version
* Low rigidity. Will wobble under load, acceleration and deceleration
* Flex pressure might need to be tuned in CAD (dependent on a good parametric generator)

# Bootstrap axis
*Status: One axis made, not yet tested*
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/hootstrap/img/t2_skemake2.jpg)

**Pros**
* Axis and axis plate can be made with traditional woodworking equipment or be ready made hardware like a shelf

**Cons**
* Requires skillful positioning of bearing holders and rack
* Requires a manual wood working skills
* Bearing holders takes a long time to print

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/hootstrap/img/assembly.jpg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/hootstrap/img/slide_test.gif)

# Proper axis
*Status: Concept phase, early ideas*
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/fabricatable-axis-proper/img/proper-axis-sketch-isometric.PNG)

Store bought linear rails in combination with gearbox driven rack and pinion. Mounted to a sturdy beam like a rectangular section steel tube or aluminum extrusion. The steel tube can be potentially leveled with slow curing epoxy.

**Potential pros**
* High rigidity
* High positional accuracy
* Low maintenance

**Potential cons**
* Higher cost
* Less DIY
* Requires manual metal working and epoxy casting skills.

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/fabricatable-axis-proper/img/proper-axis-sketch-front.PNG)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/fabricatable-axis-proper/img/proper-axis-sketch-side.PNG)

# Archive of earlier tests


2020
Linear rail

2017
Chamfer rail
Chamfer rail rotating axis

2016

V-bird

2015
Column


