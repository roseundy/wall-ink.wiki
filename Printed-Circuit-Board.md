<img src="https://i.imgur.com/NRoH0lM.png" width="500">

The circuit board houses the esp8266 and it's supporting [circuit](https://github.com/roseundy/wall-ink/wiki/Circuit).  The electronics to drive the display are on a separate board sourced from Waveshare.  There is a notch in the PCB for the 1000uF capacitor so it will fit in the case.  See the [parts list](https://github.com/roseundy/wall-ink/wiki/Partslist) for full details of each part on the board.

### Fabricating the PCB
* [Download the file "outputs.zip" gerber file](https://github.com/roseundy/wall-ink/blob/master/electronics/outputs.zip) and do NOT unzip it.  Upload this zip file to your favorite PCB manufacturer to have the boards made.  The Eagle PCB files are also available in the electronics folder if you want to make any changes to the board and create your own gerber files.
* At the PCB manufacturer website, When asked for a "gerber file", upload the entire "outputs.zip" file.  When ordering from a manufacturer such as JLCPCB, use the defaults as seen below.  If available, make sure that the "gerber viewer" shows a circuit board that matches closely the images below.

<img src="https://i.imgur.com/FAiOSuN.png" width="500">

### Soldering
* Since the parts count on the board is relatively low, it seems to be fastest to hand solder all joints.  It did not seem to save any time using solder paste and an oven on the surface mount parts.  If the device were to be mass produced, it would then make sense to make a different version of the board that was entirely surface mount.  Since the original purpose of the project was to produce less than 100 units for production, we used through-hole hand soldered PCBs.  It took one person 3 days to carefully hand-solder 50 boards.