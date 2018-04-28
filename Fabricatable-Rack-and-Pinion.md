# Fabricatable Rack and Pinion 
The rack and pinion geometry is a central part of the fabricatable machines motion system.

It consists of a small round pinion spur gear mounted on a motor. This pinion gear fits perfectly with the gear teeth of the rack. The motor rotates the pinion and it pushes on the rack teeth and thus creates linear motion. 

![Rack and pinion gif](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/chamferrail/img/rack_n_pinion.gif)

[Rack and pinion on wikipedia](https://en.wikipedia.org/wiki/Rack_and_pinion)
## Geometry
The rack and pinion geometry in the fabricatable machines are based on a cycloid curve:

[Cycloid math on Wolfram Alpa](http://mathworld.wolfram.com/Cycloid.html)

The reasons for this choise are primarily to allow easy 3-axis CNC milling of both rack and pinion and that it allows for a low backlash design. 

_A comparison with involute gears [(wikipedia link)](https://en.wikipedia.org/wiki/Involute_gear) of the same sizes would be welcome._

## Size and maximum force
The size of the effective circumference of the pinion translates into the maximum pushing force it can develop from the it is rotated with. A large pinion will give a small force and vice versa.

Pcirc = Effective circumference of the pinion

Tmax = Max motor torque

Ma =  Pcirc / 2 / Pi = Moment arm in meters 

Fmax = Tmax / Ma = Max pushing force

Example: 

* Tmax = 3Nm Stepper motor [(Aliexpress link)](https://www.aliexpress.com/item/NEMA24-3Nm-425oz-in-Integrated-Closed-Loop-Stepper-motor-with-driver-36VDC-JMC-iHSS60-36-30/32822797339.html)
* Pcirc = 60 mm effective cicumference pinion [(pic)](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/chamferrail/img/tapping_pinion.jpg)

Pcirc = 60 mm = 60 / 1000 m = 0.06 m

Ma = 0.06 / 2 / Pi = 0.0095 m

Fmax = 3 / 0.0095 = 314 N

1 N of force can lift ca 0.1 kg (0.22 lbs) so an axis with the above specifications can in theory lift a 31 kg weight (68 lbs) or push sideways with equal force

_Please note that these are teoretical max values, friction will lower the actual value_


