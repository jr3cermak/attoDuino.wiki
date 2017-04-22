# Arduino IDE 1.8.2 (MacOS 10.10.*)
## Installation
* Install Arduino IDE
  * Note the install location of the Arduino IDE
  * /Applications/Arduino.app/Contents/Java/hardware
* Download this repo as a zip file.  Likely attoDuino-master.zip.
* unzip attoDuino-master.zip (should create a directory attoDuino-master)
* mkdir /Applications/Arduino.app/Contents/Java/hardware/attoDuino
* mv attoDuino-master /Applications/Arduino.app/Contents/Java/hardware/attoDuino/cortex-m4
## Flash
### Updating flash from the IDE
* Power up holding the left button (power connector is at the bottom) 
* Holding the left button while briefly pressing the right button
* The led should turn blue indicating ready for flash update
### Flash
* Hit the "Upload" icon in the Arduino IDE.   It will compile the sketch and begin the upload process.
* Sometimes this process may fail in which you need to retry and or hit the right button to reset and run the program.
***
Also works with Arduino IDE 1.6.5 (MacOS 10.11.*)