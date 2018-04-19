Hattori1 is currently available for public use at bitraf hackerspace in Oslo, Norway. You need to take a course before you can use the machine. Courses are announced on bitrafs [meetup page](https://www.meetup.com/bitraf/events/).

# Preparing the machine
- Make sure the machine is off by pressing the **red off button** on the left side of the machine
- Pull the bed out of the machine.
- Drill a hole in each corner of you material and mount with screws
- Vacuum clean the machine if dusty
- Turn on the machinne
- Start the Hattori-control program on the small laptop next to Hattori *(shortcut on the desktop)*
- Press the connect icon in top middle of the screen
- Start the spindle warmup routine *(desktop/hattori_config/warmup_routine.gcode)*

# Setting up a job in V-Carve
- Start the desktop computer to the left of Hattori *(make sure it boots in Windows, the postprocessor is currently only installed there)*
- Start V-Carve
- Create a new file
- Set the X and Y job dimensions to the size of Hattoris bed. Width: **150mm** Height: **220mm**
- Set the the material thickness to the thickness of the material you are cutting
- Set Z zero to **above** your material
- Set XY datum position to bottom left
- Hit **OK**

# Creating a toolpaths with V-Carve
- Vectric has good tutorials on creating toolpaths with V-Carve [here](http://support.vectric.com/tutorials/V9/?software=3&category=1&order=1). There are also regular courses in V-Carve at [bitraf](https://www.meetup.com/bitraf/events/).
- On Hattori we always work with X and Y zero at the bottm left corner off the bed. The white canvas in V-Carve is the same size as Hattoris bed *(150mm x 220mm)*. Use the canvas and measurement tape to place the parts in the correct position in V-Carve.
- There is a tool library set up with recommended bit settings for Hattori
- In general you feedrates should be 33% faster than what you would use on a shopbot. *(Because hattoris spindle can run at 24000rpm. That is 6000rpms faster than the shopbots max 18000rpm.)*
- Your pass depth should be about 40% less than you would set up on a shopbot. *(Because the motors and spindle is not as powerful as on the shopbot)*
- When cutting out parts you should add 0.5mm extra cut depth. *(no need for more than 0.5mm because the autohoming is very precise)*

# Exporting toolpaths from V-Carve
- Double check that you have entered the correct material thickness in the job setup
- Click the floppy disk icon to enter the toolpath export menu *(on the right hand panel)*
- Make sure the Hattori post processor is selected from the drop down menu
- Hit the **Save toolpath(s)** button and save the job in your personal dropbox folder at bitraf

