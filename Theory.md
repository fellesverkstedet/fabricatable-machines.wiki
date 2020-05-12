#  Design considerations

### Guidelines
* Digital means distributable and reproducible
* Design for reproducibility: Don’t make it fancy, make it simple
* Optimize your bill of materials (BOM). Use parts that are cheap and easy to source
* Sticking to standard fab lab inventory machines. Metaphor: Native browser compatibility vs custom plugins
* Design for simple machine use, not fancy techniques. Avoid two-sided milling if possible. Tolerate badly configured machines. Accept runout, overhangs etc.
* Reduce time required to machine/print/cut. If it is easy and fast to do, it will be done often.
* Digital fabrication means cheap complexity in part. Increase part complexity to reduce part count and assembly time.
* Make it simple to assembe. A machine should ideally be easy to build and not require handcraft skills.
* Make it easy to tune and maintain. *(The holy grail is to make a reliable machine that can easily be operated by others. Most DIY machines become dust collectors)*
* How far do you want to go? Buy a kit from china and make the box around it? Or push the boundaries of  DIY level and machine design freedom?


###Choosing a digital fabrication technique

**3D printers**

the good:
* Easy complexity in parts, means low part count
* Easy to operate
* Common practice. Thingiverse and reprap

the bad:
* Slow
* Unreliable
* Inaccurate – (everything warps and parts require heavy post processing: filing, drilling, edge breaking etc.)
* Weak materials (even fiber reinforced filaments suffer from z axis delamination)
* Only suitable for making small parts


**Laser cutters**

the good:
* Super easy to use
* Fast
* Reasonably accurate *(hampered by concave laserbeam and mirror alignment*

the bad:
* Only 2D cut and raster engrave with tricky Z depth
* Weak materials *(Delrin/POM is the only lasercutable material you can't break with your fingers)*
* Designing 2D to become 3D requires more skills and assembly


**CNC mills**

the good:
* Very fast *(a ShopBot alpha cut at the speed of a 700w lasercutter)*
* Very accurate
* Real hardcore materials *(Aluminum, brass, bronze, steel and thick Delrin/POM)*
* High resolution 3D surfaces
* Reasonable geometry complexity
* Can make tiny and precise parts
* Can make really big parts

the bad:
* Twosided milling or mulitpart assembly require more design and operator skill
* Most Fab Labs have shopbots in terrible condition *(unreliable, or low performance)*
* Parts needs fixturing, requires skill and planning
* Big machines are scary
* Current software toolchain sucks


### Axis types
* Tensioned wire - example: Thorbjørns hang printer
* Articulated joints - example: Thor DIY robot arm
* Unsupported linear rail - example: most diy 3D printers, Nadyas MTM stages
* Supported linear rail - example: most standad fab lab machines, the chamfer rail system
![Axis types](./img/axis-types.jpg)
Our chamfer axis design fascilitates both supported and supported linear axis config. For making good CNC milling machines, we bolt the axis to the frame or gantry of the machine at even intervals.


### Drive types
* Simple wire
* Timing belt
* Lead screw
* Rack and pinion
* Linear motor

We have identifed rack and pinion as the easiest system to fabricate from scratch using standard fab lab machines (ShopBot). In order to have as little backlash and as high resolution/torque as possible we have developed [our own](https://github.com/fellesverkstedet/fabricatable-machines/Module development/Roller rack and pinion) geometry generator for CNC mill friendly rack and pinon.


### Motors

Three levels of steppers price and performance
* Wantai
* Oriental open loop
* Oriental closed loop

Closed VS open loop. The simplicity of steppers


### Motor drivers
* Polulo - integrated in ramps
* Toshiba - danieles satsetp
* Oriental motors paired motor and drivers


### Controllers
**Stand alone:**
* Ramps 1.4
* Replicape

**Tethered to a PC:**
* LinuxCNC
* Gestalt nodes
* Stepoko board
* Smoothieboard
* TinyG

### Controll software:
* Windows terror
* Linux terror
* Custom full screen skin dream *(what if you could see only the buttons you need, yet have easy access to advanced settings?)*


### CAM software:
**Browser based**
* Fab modules *(score:6)*
* Mods *(score:7)*
* Makercam *(score:3)*

**Desktop based**
* V-Carve *(score:5)*

**CAM inside CAD program**
* Fusion360 *(score:8)*
* Freecad *(score:6)*
* Bark beetle *(score:10)* *(disclosure: Jens Dyvik has written this guide, made Bark Beetle and determined the score point criteria bellow)*

Different scorepoints:
* Open source
* Free to install
* Do not require other non open source software to run
* Has Profile, Pocket and 3D mill
* Makes precise 3D milling
* Suports ramped plunge *(for milling metals)*
* Supports drill *(for hold down)*
* Supports tabs *(for parts without internal holes)*
* High speed/trochoidal milling *(for milling metals on weak machines)*
* Can be integrated with parametric models *(for smooth worflows and future apllications)*
* Integrated machine controll *(its the future)*
* Has good documentation



### Existing a motion systems you can to build upon
* RepRap. Focus on FDM printing
* Alu extrusion based systems with belt drive. Focus on quick and easy. Openbuilds, Shapoko, X-Carve
* MTM Stages by Nadya. Focus on modular, reconfigurable and expandable machines
* Chamfer rail by Jens and Jon, in Fabricatable machines development. Focus on making a larger degree of your own machine for maxiumum freedom in form, function and scale. 



# The actual doing
### Steps overview as of 2017-11:
![Fabrication steps overview](./img/fabricatable_machines-steps_overview_2017.jpg)

### Sourcing part and materials:
* Co-ops – buy together for discounts and efficiency *(if a fab lab stock necessary parts and materials, the threshold for people to start to building their own machines gets much lower)*
* Buy from source - find factory webshops
* Buy locally if the vendors don't suck
* Consider registering your own company – gives purchases almost half price in many countries *(no VAT and reduced tax)*


### CNC mill machine preparation:
* Find sharp/new milling bits
* Clean collets and chuck
* Make sure that the sacrafial layer *(spoil board)* is well secured and freshly surfaced
* Grease rack, clean rails
* Tighten motors on all axis
* Check v-wheels for slop
* Configure ramp values/ acceleration in control software *(shopbot control software corrupts its own config file while when it crashes, keep a backup config file at hand)*
* Make sure you have good screws and washers for hold down


### Fabricating the parts
* Test a small part first
* Test the entire design in a cheap material
* Do it yourself, tell your instructor to level up and let you operate the machine
* Remember to document during the process


### Assembling your machine
* Remember to RTFM *(read the f****** *manual)*


### Tuning / calibrating your machine:
* Be patient like a Zen master. Great machine calibration give great rewards.
* Tweak the pressre of you glide blocks/ v-wheels before with the pinion disengaged from the rack
* Tweak the pinion pressure on the rack with the help of the motor plates once you are done with the glide bloacks / v-wheels
* If you are real fancy you use software to compensate for unenven motion

### Using your machine and sharing back:
* Make spare parts
* Make another machine for a friend
* Improve it *(maybe make a new actuator for a new function)*
* Dont be shy about giving back by sharing improvements *(we use github because it makes it easy and scalable to be multiple contributors to a project)*
* Make tutorials
* Make example files
* Tell authors about what you have made and what it meant to you *(positive feedback fuel further open development)*



# Rack and Pinion 
The rack and pinion geometry is a central part of the fabricatable machines motion system.

It consists of a small round pinion spur gear mounted on a motor. This pinion gear fits perfectly with the gear teeth of the rack. The motor rotates the pinion and it pushes on the rack teeth and thus creates linear motion. 

[Rack and pinion on wikipedia](https://en.wikipedia.org/wiki/Rack_and_pinion)

<details><summary>AIMATION</summary>
<img src="https://github.com/fellesverkstedet/fabricatable-machines-archive/blob/master/chamferrail/img/rack_n_pinion.gif">
</details>

### Cycloid Geometry
The rack and pinion geometry in the fabricatable machines are so far based on a cycloid curve. 

The reasons for this choice are primarily to allow easy 3-axis CNC milling of both rack and pinion and that it allows for a low backlash design. 

A cycloid is the curve described by a point on a rolling circle. This curve describes the path of the center of a pinion tooth.

[Cycloid math on Wolfram Alpa](http://mathworld.wolfram.com/Cycloid.html)

<details><summary>AIMATION</summary>

![Cycloid animation](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/Cycloid_f.gif)

_Animation by [Zorgit](https://commons.wikimedia.org/wiki/User:Zorgit)_

</details>


![Cycloid with radius 1 ](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/cycloid_radius_1_with_scale.svg)

This curve is a .SVG file of a cycloid for a pinion with radius 1 _(Made with [http://fooplot.com](http://fooplot.com))_ It can be downloaded and and scaled, here is a [clean version without the axis and grid](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/cycloid_radius_1.svg) 
and an [Inkscape friendly version](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/cycloid_radius_1_inkscape.svg)

### Involute geometry

Most industrial rack and pinion systems use gear profiles based on the involute curve.

There are two main ways of generating involute rack and pinon geometry. Generating the pinion curve for a know rack or designing a rack tooth profile and "cutting" the pinion to match it.

Standard involute curve [Math](http://mathworld.wolfram.com/CircleInvolute.html)

An umodified rack and pinon based on the involute curve would have completely straight flat sides on the rack teeth and the pinion teeth sides would follow the curve of a spiral. The kind of spiral you get if you unwind a piece of string from an axis. 

Involute spiral

![Involute spiral](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/involute_spiral.svg)

[Clean curve for CAD](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/involute_clean_origo_in_corner.svg)

_(Made with [http://fooplot.com](http://fooplot.com))_ 

Straight rack teeth

![Straight rack](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/Tip_radius.jpg)

_Made by [GearHeads](https://en.wikipedia.org/wiki/User:GearHeads)[CC_BY_SA-3.0](http://creativecommons.org/licenses/by-sa/3.0/) via Wikimedia Commons_

However, the geometry is often modified slightly to increase performance, smooth running, reduce wear, increase strength or for manufacturing reasons.

[Modifying the involute profile](https://khkgears.net/new/gear_knowledge/gear_technical_reference/involute_gear_profile.html) 

### Proof of concept invote rack and pinion for fabricatable machines

Base configuration: Pressure angle 6.8 deg, pitch 5 mm, 8 teeth, module 1.5915 mm, base circle Ø12,64 mm.
Modifications: Rack tooth tip rounded to reduce undercut.

[STEP model](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/involute_rack_STEP.step)

[Fusion360 model](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/involute_rack.f3d)

<details><summary>ANIMATION</summary>

![Involute gif](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/involute_rack_n_pinion.gif)

</details>

Vs cycloid

<details><summary>ANIMATION</summary>

![Cycloid gif](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/cycloid_rack_n_pinion.gif)

</details>

Both use 40mm effective dia and 8 mm core.

Involute

![Involute](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/involute_both_position.JPG)

Cycloid

![Cycloid](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/cycloid_both_position.JPG)


[Cycloid DXF of rack and pinion](https://github.com/fellesverkstedet/fabricatable-machines/raw/master/wiki-media/40_circ_8_teeth_pinion_and_cycloid_rack.dxf)

## Pinion size and maximum rack pushing force
The size of the effective circumference of the pinion translates into the maximum pushing force it can develop from the torque it is rotated with. A large pinion will give a small force and vice versa.

Pcirc = Effective circumference of the pinion

Tmax = Max motor torque

Ma =  Pcirc / 2 / Pi = Effective pinion radius = Moment arm in meters 

Fmax = Tmax / Ma = Max pushing force

Example: 

* Tmax = 3Nm Stepper motor [(Aliexpress link)](https://www.aliexpress.com/item/NEMA24-3Nm-425oz-in-Integrated-Closed-Loop-Stepper-motor-with-driver-36VDC-JMC-iHSS60-36-30/32822797339.html)
* Pcirc = 60 mm pinion effective cicumference [(pic)](https://github.com/fellesverkstedet/fabricatable-machines-archive/blob/master/chamferrail/img/tapping_pinion.jpg)

Pcirc = 60 mm = 60 / 1000 m = 0.06 m

Ma = 0.06 / 2 / Pi = 0.0095 m

Fmax = 3 / 0.0095 = 314 N

1 N of force can lift ca 0.1 kg (0.22 lbs) so an axis with the above specifications can in theory lift a 31 kg weight (68 lbs) or push sideways with equal force

_Please note that these are theoretical max values, friction will lower the actual value_

### Using a stepper motor

All fabricatable machines so far uses stepper motors. The reasons for this are that they are easy to control, cheap and common. Many stepper motors have a built in position resolution of 200 steps per revolution. Gearboxes or micro-stepping drivers can be used to increase the position resolution. However gearboxes add cost, weight and can be a source of backlash. 

### Pinion size and precision when micro stepping 
The motors used in the fabricatable machines are often stepper motors [(wikipedia link)](https://en.wikipedia.org/wiki/Stepper_motor), these motors pass through a fixed number of electromagnetic positions per revolution called "steps" and most stepper motors have 200 "full steps" per revolution. 

Example: 

* 200 steps per revolution

* Pcirc = 60 mm pinion effective circumference 

Pcirc / 200 = 0.3mm Linear motion per full step

This is the smallest possible motion that can be made with full pushing force.

It is possible to make the motor move in smaller increments then the full steps, this is called "micro-stepping". 

**However** the smaller the (micro)step that is attempted, the less force will be generated by the motor per step.  If the generated torque is lower than the frictions and resistances in the motion system then the stepper will not move but rather apply a "magnetic spring force" in the desired direction. This generated force is not constant for all microsteps some will apply a little more and other a little less, depending on the motor and the stepper driver particular specifications.   

[Micro-stepping myths](https://www.micromo.com/media/wysiwyg/Technical-library/Stepper/6_Microstepping%20WP.pdf) [(Mirror)](http://www.machinedesign.com/archive/microstepping-myths)
[Discussion of the micro-stepping myth article](https://openbuilds.com/threads/torque-and-micro-stepping.9235/)

![Micro-step torque](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/incremental_torque.png)

This is similar to what happens when you try to manually force the motor shaft away from it's held position. A microscopic turning of the axis generates almost no counter torque from the motor but as you push further the counter force builds up until you are fighting the full torque of the motor. It will feel like you are fighting a magnetic spring. If you press harder than the motor can resist then it will "slip" past the next full step and again feel springy, but in a new held position.

Example:

* 200 full steps per revolution stepper motor
* This assumes a theoretically perfect stepper motor and driver, a measured curve will have more irregularities [Torque and micro-stepping for different stepper drivers](https://hackaday.com/2016/08/29/how-accurate-is-microstepping-really/) 
* Set to ANY microstepping level
* We force the motor half a (full)step out of position

Result: The counter force against our fingers will be ~71% of the full force the motor can generate.

![Deflection torque](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/deflection_torque.png)

The exact same amount of force will be generated if the shaft is held fixed (by you or by friction) and the stepper driver is instructed to:
* take a half step forward, or
* take 2 quarter steps forward, or
* 4 steps forward with 1/8 microstepping level set on the stepper driver
* etc... 

Exception: Many stepper drivers are programmed to reduce the motor holding torque after they are left standing still for a short while, they do this to reduce unnecessary heat buildup in the motor since they assume that more force is needed to move the load than to hold it.

Here is a graph comparing three pinon sizes and the maximum theoretical pushing forces that they can generate using the same motor.![pinion force with microsteps](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/theory/img/pinion_force_200s_3Nm_motor.png)

In this example the friction forces are 280 N and the motion system will not move if the force generated is below that. Meaning that for example the @60 mm pinion would not be able to make moves smaller than 0.2 mm, regardless of the micro-stepping level. Please note that these are theoretical max values so the actual smallest possible movement increment will be even less.

### Is it better to not microstep?

In summary No, the advantages outweigh the drawbacks in the case for micro-stepping. The biggest advantage is increased position resolution (finer step size) at a small cost in torque which is easily made up for by the other advantages of reduced noise and smoother motion.

[Microstepping gives you a turning torque that is ~71% of the max hold torque](https://www.cnczone.com/forums/stepper-motors-drives/13678-effect-microstepping-torque.html#post127081) 

[About ~10% torque loss from microstepping vs full step](https://www.linengineering.com/news/in-the-media/how-to-use-microstepping-to-get-more-torque/) _(Contradicts other sources)_
