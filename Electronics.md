*(please help improve this page)*

### Controll electronics
- [Our very own GRBL shield](https://github.com/fellesverkstedet/fabricatable-machines/blob/master/hrbl-shield/README.md) for fabricatable machines

### Control firmware
- [Grbl on arduino](https://github.com/gnea/grbl/wiki)
- [Redeem on beaglebone black](https://replicape.github.io/)

## OctoPrint with Grbl Plug-In (...in progress...)
### Required Materials
* Raspberry Pi
* Raspberry Pi Wifi Adapter (only needed if you are **not** using a Raspberry Pi 3 with a built-in WiFi module)
* Power cord for Raspberry Pi
* Control Board

### What To Do
There is a brief and good tutorial on how to setup OctoPi on the OctoPrint [website](https://octoprint.org/download/), a portion of these instructions paraphrase that tutorial. 
* The first step is to download the latest version of OctoPi from the [link](https://octoprint.org/download/) given above.

![OctoPi](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-09-18%20at%202.38.35%20PM.png)

* Unzip the file and install the contained *.img* file to an SD card. Alternatively, use a flashing program like [Etcher](https://etcher.io/).

![Etcher](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-10-18%20at%203.50.47%20PM.png)

* Configure your WiFi connection by editing *octopi-wpa-supplicant.txt*. The file can be found on the root of the flashed card. **NOTE:** it is important **not** to use WordPad (Windows) or TextEdit (MacOS X) when editing the file because they can mangle formatting.
  * Enter WiFi network
  * Change country

![supplicant](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-10-18%20at%204.04.46%20PM.png)

* Insert the micro SD card into your Pi.
* Plug in the Pi's power cord.
* It is now strongly recommended you change the password to your Pi, instructions to do so can be found in "SSH into Pi" below.
* You can now access the Pi through *http://octopi.local*.

### [Grbl Plugin](https://plugins.octoprint.org/plugins/octoprint-grbl-plugin/)
* Download plugin on OctoPrint. 
  * Go to *http://octopi.local* -> "Settings" -> "Plugin Manager" (located on left sidebar) -> "Get More" -> search for "Grbl" and download. (*You might need to press the settings icon and select "Refresh list from Repository" in order to be able to search*)

![getMore](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-09-18%20at%202.15.50%20PM.png)

* You now need to change some settings for the Grbl plugin to work.
  * "Settings" -> "Serial Connection" -> "Firmware & protocol" -> Set "Send a checksum with the command" to "Never"

![checksum](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-09-18%20at%202.13.50%20PM.png)

  * "Settings" -> "Serial Connection" -> "Firmware & protocol" -> Scroll down to "Protocol fine tuning" -> Expand "Advanced options" -> Set "Hello command" to "M5"

![helloCommand](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-09-18%20at%202.14.54%20PM.png)

  * "Settings" -> "Serial Connection" -> "Behavior" -> "Error handling" -> Set "What to do on a firmware error (Error: or !!)" to "Ignore"

![ignore](https://github.com/leomcelroy/fabricatable-machines/blob/master/wiki-media/electronics/Screen%20Shot%202018-09-18%20at%202.14.25%20PM.png)

### Other octoprint plugins we recommend
- [Autoselect uploaded files](https://plugins.octoprint.org/plugins/autoselect/)
- [Dark theme](https://plugins.octoprint.org/plugins/themeify/)

### Troubleshooting WiFi
You may encounter some issues connecting to the WiFi network. I recommend troubleshooting by booting the Pi while connected to the network through an ethernet cable.
* Hook Raspberry Pi up to the network using an ethernet cable.
* SSH into Pi
* Check network
* Change WiFi settings
* Useful Links
  * https://www.makeuseof.com/tag/setup-wi-fi-bluetooth-raspberry-pi-3/
  * http://www.circuitbasics.com/how-to-set-up-wifi-on-the-raspberry-pi-3/

### SSH into Pi
* Log into the Pi via SSH.
  * Enter "ssh pi@octopi.local" into your terminal window. PICTURE
  * The default username is "pi" and the default password is "raspberry". 
  * **NOTE:** It is recommended that you change the password using the *passwd* command.
  * Also can change password with *sudo raspi-config*.
* https://www.raspberrypi.org/documentation/remote-access/ssh/

### Setting up webcam (..more..)

### Other Useful Commands
*sudo halt* to shutdown Pi
