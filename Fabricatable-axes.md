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
* Medium to high positional accuracy
* Medium ridity
* No exotic hardware

**Cons**
* Requires large format CNC milling machine
* More vulnerable to dust build-up than v-wheels and linear rails
* Many tuning points
* Tuning requires patience

### First tests aluminum version

The roller axis is a linear guide system that uses 12 ball bearings mounted on eccentrically adjustable spacers. 
This design is made from aluminium plate.

For a self adjusting roller axis made from plastic see Rake Reeds work [here](https://gitlab.cba.mit.edu/jakeread/rctgantries)

### Files
* [Link to Fusion 360 model of the test axis](https://a360.co/2tS8lvi)
* [Link to Step model of the test axis ](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/Roller_carriage_without_dust_protection%20v5.step)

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

### Files dust cover

* [Fusion 360 model of dust cover with cutter](https://a360.co/2KH44RR)
* [Fusion 360 model of viper holder](https://a360.co/2KHZvXn)

[More info and a full working set of vipers and dust covers for Humprey v2](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc/humphrey_v2/3d_prints)

### Pictures dust cover
![Dust cover and test platform](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/Roller%20axis/img/assembled-cover-test.jpg)

The roller axis and dust cover system has successfully been installed on Humphrey v2! 

[All about Humhprey v2](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc#humphrey-v2)

[Just the vipers and dust covers](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc/humphrey_v2/3d_prints)

# Flex axis
*Status: Early test prints, not yet tested on a machine*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/rotary_herring_axis.jpeg)

A linear and rotary axis that needs no tuning. Even the bearings are 3D printed, resulting in a very accessible BOM. The herring bone type gear helps stabilize against sideways loads. The pressure from the flexures compensates for the backlash in the 3D printed bearings.

**Pros**
* No tuning needed
* Can be made with only a 3D printer
* Only M3 screws and stepper motor needed
* High positional accuracy
* Suitable gateway drug to machine building

**Cons**
* Low rigidity. Will wobble under load, acceleration and deceleration
* Flex pressure might need to be tuned in with the Freead parametric generator files

### Files
* [Stl](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/herring-axis/stl) files for direct 3D printing
* [Parametric freecad](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/herring-axis) files for generating custom axis lengths and rotation ratios

Dependencies for parametric generator: [Freecad](https://www.freecadweb.org/) open source CAD program with Fastener and Gear workbenches installed *(the workbenches can be installed from the "Add-on manager" inside of Freecad)*. Once you have a file open in freecad, double click on the "Spreadsheet" object to edit inputs *(axis width, height, tolerance etc.)*. It can be nice to dock the 3D window and the spreadsheet window side by side.

### Pictures
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/linear_herring_axis_bottom_side.jpeg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/linear_herring_axis_top_side.jpeg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/rotary_herring_axis_topside.jpeg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/rotary_herring_axis_backside.jpeg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/herring_roller_bearing_with_threads%20and_hex_key_hole_for_assembly.jpeg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/rotary_herring_axis_parts.jpeg)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/rotary_herring_axis_pinion_detail.jpeg)

### To do (as of 23 June 2020)
* Test the herring flex axis on a complete machine
* Refine/redo parametric generators
* Develop solution for making longer axes with 3D printed modular rack pieces and lasercut/milled flat parts
* Test herring rack on V-slot / C-Beam extrusion *(potential hybrid between flex axis and ready made alu extrusion from Openbuilds / Oooznest, see images bellow)*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/heering-axis-for-v-slot-extrusion-perspective.PNG)
*Printing many modular rack pieces will take time, but require little manual labor. Damaged rack pieces can be replaced easily*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/heering-axis-for-v-slot-extrusion-front.PNG)
*Note how the V-shaped profiles on the 3D printed rack part parts helps align position the rack pieces at the right height and in a parallel line*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/herring-axis/img/heering-axis-for-v-slot-extrusion-side.PNG)
*The rack pieces could screw into nut pieces with M3 screws*

### Attributions
* Herringbone involute gear and rack with the [FCGear](https://github.com/looooo/freecad.gears) Freecad workbench by [looooo](https://github.com/looooo)
* Threads for fastener with the [Fasteners](https://github.com/shaise/FreeCAD_FastenersWB) Freecad workbench by [shaise](https://github.com/shaise) and [ulrich1a](https://github.com/ulrich1a)
* Dual arm flexures from from the the great work of Jake Read at [CBA](https://gitlab.cba.mit.edu/jakeread/pgd)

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
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/fabricatable-axis-proper/img/proper-axis-sketch-isometric.PNG)

Store bought linear rails in combination with gearbox driven rack and pinion. Mounted to a sturdy beam like a rectangular section steel tube or aluminum extrusion. The steel tube can be potentially leveled with slow curing epoxy.

**Potential pros**
* High rigidity
* High positional accuracy
* Low maintenance

**Potential cons**
* Higher cost
* Less DIY
* Requires manual metal working and epoxy casting skills.

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/fabricatable-axis-proper/img/proper-axis-sketch-front.PNG)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/fabricatable-axis-proper/img/proper-axis-sketch-side.PNG)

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


