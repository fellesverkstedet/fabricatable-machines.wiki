*(please help improve this page)*

zhe brains!

### [Grbl on arduino](https://github.com/gnea/grbl/wiki)

### [Redeem on beaglebone black](https://replicape.github.io/)

or fabricate your own

### [Fab your own grbl controller](https://github.com/satshakit/satshakit)

## OctoPrint with Grbl Plug-In (...in progress...)
### Required Materials
* Raspberry Pi
* Raspberry Pi Wifi Adapter (only needed if you are **not** using a Raspberry Pi 3 with a built-in WiFi module)
* Power cord for Raspberry Pi
* Control Board

### What To Do
* There is a brief and good tutorial on how to setup OctoPi on the OctoPrint [website](https://octoprint.org/download/), a portion of these instructions paraphrase this tutorial. 
* The first step is to download the latest version of OctoPi from the [link](https://octoprint.org/download/) given above.
* Unzip the file and install the contained *.img* file to an SD card. Alternatively, use a flashing program like [Etcher](https://etcher.io/).
* Configure your WiFi connection by editing *octopi-wpa-supplicant.txt* (DO WHAT TO IT WITH SCREENSHOTS). The file can be found on the root of the flashed card. **NOTE** it is important not to use WordPad (Windows) or TextEdit (MacOS X) when editing the file because they can mangle formatting.
* Plug in the Pi's power cord.
* Log into the Pi via SSH (HOW TO SSH, is this even possible before enabling it on Pi). The default username is "pi" and the default password is "raspberry". It is recommended that you change the password using the *passwd* command.
* You can now access the Pi through *http://octopi.local*.

### Grbl Plugin
* Download plugin on OctoPrint.
* Change settings that need changing (with pictures!)
* Ones listed on site and the error handling

### Troubleshooting WiFi
* Hook Raspberry Pi up to the network using an ethernet cable.
* Enable SSH
* SSH into Pi, check network, change wifi settings

https://www.raspberrypi.org/documentation/remote-access/ssh/
