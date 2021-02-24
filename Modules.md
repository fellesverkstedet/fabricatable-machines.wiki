The [module development](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development) folder contains individual machine components under development. The different modules combine to make a [Fabriactable axis](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Fabricatable-axes), and several Fabricatable axes combine to make a [Fabricatable machine](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Machine-family). The modules are in various stages of development, some are rough ideas, some are refined and tested and some are abandoned. Bellow you find an overview of the most relevant modules.
* [CNC friendly rack and pinion](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Modules#cnc-friendly-rack-and-pinion)
* [CNC friendly gears](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Modules#cnc-friendly-gears)
* [Eccentric bearing bushing](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Modules#eccentric-bearing-bushing)
* [Hootstrap bearing holders](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Modules#hootstrap-bearing-holders)
* [HRBL machine control shield](https://github.com/fellesverkstedet/fabricatable-machines/wiki/Modules#hrbl-machine-control-shield)

***

# CNC friendly rack and pinion
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/cnc-friendly-rack-and-pinion/img/cnc-friendly-rack-and-pinion.PNG)

Our CNC friendly rack and pinion can be fabricated faster and easier than classic involute gears when using a 3 CNC axis milling machine. Since there are no sharp internal corners the geometry can be milled with larger bits. The pinion teeth are stronger than an equivalent involute gear teeth with the same tooth count and circumference. The tooth profile is based on the profile of cycloid curve and is very similar to classic bike chain roller and gear geometry.

This allows us to have a small enough pinion that no gearbox is needed between the stepper motor and drive system, while still having low levels of backlash. This simplifies machine builds and reduces cost. We have published files in a wide variety of formats, including customizable parametric generators:
* [DXF](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/dxf)
* [STEP](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/step)
* [SVG](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/svg)
* [Freecad](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/freecad) *(with parametric generator)*
* [Rhino and Grasshopper](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/rhino-and-grasshopper) *(with parametric generator)*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/cnc-friendly-rack-and-pinion/img/screenshot-freecad-generator.PNG)
*Freecad file with parametric interface*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/humphrey-large-format-cnc/img/wood-humphrey-making-of-joined-rack-detail.JPG)
*Joined rack on Humphrey wood version*

### Lessons learned from working with CNC friendly rack, pinion and gears

Our design of the rack profile was inspired by the [OpenSCAD Roller Pinion Rack Profile](https://www.thingiverse.com/thing:18110) by [dammitcoetzee](https://www.thingiverse.com/dammitcoetzee) on Thingiverese. Which again was inspired by the commercially available [Nexen roller pinion](https://www.nexengroup.com/nxn/products/prod-nav/lp/Roller+Pinion+System). The nexen product uses high quality needle bearing cylinders as pinion teeth. We decided to explore the possibility of using a low friction low wear plastic like POM/Delrin for the pinion and have dumb static teeth and a single part instead. This would simplify BOM and fabrication _(making it more **Fabricatable**!)_ while keeping the large radius of internal corners so that the parts can be fabricated fast, cheap and easy with a CNC mill. Since the pinion has only 8 teeth and the rack several hundred we tweaked the proportions so that our standard pinion can be fabricated with a 1,5mm diameter bit or smaller, while the rack can be milled with a 3mm diameter bit or smaller. This helps keep overall fabrication time down.

Narrowing the pinion tooth gaps and having a low tooth count has been important, because the a small circumference on the pinion makes it possible to have relatively stiff and high resolution positioning without a gearbox _(all professional CNC milling machines with a rack and pinion drive uses a gearbox in order to get sufficient stiffness)_. We also added a flat on the outer part of the pinion teeth for dust relief, because it is only the sides of the arc that makes the pinion tooth that does the positioning.

Here is a summary of the our testing so far:

**Fails**
* 

**Wins**
* 

***
# CNC friendly gears
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/cnc-friendly-rack-and-pinion/img/cnc-friendly-gears-inside-and-outside-example.png)

These gears are meant for driving rotary axes, gearboxes and more. The files published are meant for our standard 8 tooth pinion on an 8mm Nema23 motor shaft. But you can both scale the files and use the parametric generator in Grasshopper to generate custom gears. We have published gear ratios from 1:2 to 1:20 in both internal and external teeth versions:

* [DXF](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/dxf)
* [SVG](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/svg)
* [Rhino and Grasshopper](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/cnc-friendly-rack-and-pinion/rhino-and-grasshopper) *(with parametric generator)*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/cnc-friendly-rack-and-pinion/img/cnc-friendly-gears-1.PNG)
*Gear ration 1:2 to 1:6*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/cnc-friendly-rack-and-pinion/img/cnc-friendly-gears-2.PNG)
*Gear ration 1:7 to 1:20*

***
# Eccentric bearing bushing
*Not yet tested, test feedback welcome*
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/img/eccentric-bearing-bushing-assembly.PNG)
*Assembly before mounting to machine*

The eccentric bushing makes it possible to fine tune the position of a bearing against a rail. It is a simple 3D printed part and takes 5-10 minutes to print. It is designed *not* to take any loads from the bearing, but only assist in positioning the screw holding the bearing. Once the nut and screw is tightened, the load is transferred to the large washer on either side of the carriage stock.

Thanks to the large washers that spreads the clamping force, the design permits machines to be made from softer and easier to mill materials than the open builds eccentric nut. The large washers and short distance from stock to bearing also increases rigidity. You only need regular easy to find hardware and it makes for a much cheaper solution than ready made-eccentric stud type track rollers.

It is important to have a snug but not too tight fit inside the milled hole in the carriage. It is also important that your screw can self-tap in the bushing. So you might need to adjust the tolerances in the parametric [Freecad file](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/freecad-eccentric-bearing-bushing-generator.FCStd) to find the optimal parameters matching your 3D printer. Use a wrench or pliers to hold the flats when screwing. Don't forget to add the bearing, a small washer and a large washer to the screw before you screw on the eccentric bushing.

BOM per bearing: 1 3D printed eccentric nut, 1 hex head machine screw, 2 large washers, 1 small washer and 1 nut.

* [STL](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/eccentric-bushing-for-wooden-humphrey-m5-screw-9mm-hole-8mm-stock.stl) *(for replacing KRE16 track rollers on Wooden Humphrey with M5 machine screws and 16mm bearings)*
* [STEP](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/eccentric-bushing-for-wooden-humphrey-m5-screw-9mm-hole-8mm-stock.step) *(for replacing KRE16 track rollers on Wooden Humphrey with M5 machine screws and 16mm bearings)*
* [Freecad](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/freecad-eccentric-bearing-bushing-generator.FCStd) *(with parametric generator)*
* [Freecad assembly for illustration](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/assembly-cross-section-for-illustration.FCStd) *(cross section)*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/img/eccentric-bearing-bushing-feeacd-parameteric-interface.PNG)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/img/eccentric-bearing-bushing-assembly-cross-section-view.PNG)
*Cross section of assembly in carriage stock*

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/eccentric-bearing-bushing/img/stud-type-track-roller-kre16-pp-16x9x28-mm-kugel-lager-express.jpg)

*This is a KRE16 stud type that the eccentric bushing is meant be low cost and lower perforce alternative to*

***
# Hootstrap bearing holders
![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/hootstrap/img/3D-printed_rollers.JPG)

This is early work in progress. The files can be found [here](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/hootstrap). The goal of is facilitate the building of custom machines with only traditional wood working equipment for the instances where someone does not have access to a large format milling machine.

***
# HRBL machine control shield
![](https://raw.githubusercontent.com/fellesverkstedet/fabricatable-machines/master/hrbl-shield/img/HRBL_soldered_frontside.jpg)

The [HRBL-shield](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/hrbl-shield) makes it fast and easy to wire up favorite integrated closed loop stepper motors. It designed to be bot easy to CNC mill yourself or order ready-made from a boardhouse.

![]( https://raw.githubusercontent.com/fellesverkstedet/fabricatable-machines/master/hrbl-shield/img/Hrbl2.jpg)

***
# Timing belt geared racked and pinion

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/timing-belt-geared-rack-and-pinion/img/first-print-assembled.JPG)

![](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/Module%20development/timing-belt-geared-rack-and-pinion/img/first-print-parts.JPG)

Files [here](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/Module%20development/timin-belt-geared-rack-and-pinion)


[Back to home page](https://github.com/fellesverkstedet/fabricatable-machines/wiki)