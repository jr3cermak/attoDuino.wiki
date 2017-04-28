# Applicable versions
The following combinations have confirmed to work:
* MacOS 10.10.*
  * Arduino IDE 1.8.2
* MacOS 11.10.*
  * Arduino IDE 1.6.5
  * Arduino IDE 1.8.2
* Linux
  * [Ubuntu](https://github.com/jr3cermak/attoDuino/wiki/Linux-Ubuntu) 16.*
    * Arduino IDE 1.8.2
## Installation
* Install Arduino IDE
  * Note the install location of the Arduino IDE
  * For Mac OS, please run the Arduino IDE first and then quit.   If you install and move the attoDuino project in before the first run, the OS will think the installation is corrupted.
  * /Applications/Arduino.app/Contents/Java/hardware
* Download this repo as a zip file.  Likely attoDuino-master.zip.
* unzip attoDuino-master.zip (should create a directory attoDuino-master)
* mkdir /Applications/Arduino.app/Contents/Java/hardware/attoDuino
* mv attoDuino-master /Applications/Arduino.app/Contents/Java/hardware/attoDuino/cortex-m4
## Arduino IDE
* Set Board to AttoDuino Pro BT (mac)
* Set Port to the paired port via Bluetooth
## Flash
### Updating flash from the IDE
* Power up holding the left button (power connector is at the bottom) 
* Holding the left button while briefly while pressing the right button
* The led should turn blue indicating that it is ready for flash update
### Flash
* Hit the "Upload" icon in the Arduino IDE.   It will compile the sketch and begin the upload process.
* Sometimes this process may fail in which you need to retry and or hit the right button to reset and run the program.
# Successful upload
This is what a successful upload should look like.
```
Sketch uses 22080 bytes (8%) of program storage space. Maximum is 256000 bytes.

Application    : /var/folders/tc/22hcr2912959143hwnk51wf00000gn/T/arduino_build_305619/AttoTest.ino.bin
Program Address: 0x2800
       COM Port: /dev/cu.attoradio202-AMP-SPP
      Baud Rate: 115200
Erasing Flash:
Remaining Bytes: 00024196
00023976
00023756
[....]
00000216
00000000
Successfully downloaded to device.
```