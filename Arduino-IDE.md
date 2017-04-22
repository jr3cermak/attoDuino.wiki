# Applicable versions
The following combinations have confirmed to work:
* MacOS 10.10.*
  * Arduino IDE 1.8.2
* MacOS 11.10.*
  * Arduino IDE 1.6.5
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
* Set Board to AttoDuino Pro BT (mac or win).  Did someone figure out a Linux version?
* Set Port to the paired port via Bluetooth
## Flash
### Updating flash from the IDE
* Power up holding the left button (power connector is at the bottom) 
* Holding the left button while briefly pressing the right button
* The led should turn blue indicating ready for flash update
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
00023536
00023316
00023096
00022876
00022656
00022436
00022216
00021996
00021776
00021556
00021336
00021116
00020896
00020676
00020456
00020236
00020016
00019796
00019576
00019356
00019136
00018916
00018696
00018476
00018256
00018036
00017816
00017596
00017376
00017156
00016936
00016716
00016496
00016276
00016056
00015836
00015616
00015396
00015176
00014956
00014736
00014516
00014296
00014076
00013856
00013636
00013416
00013196
00012976
00012756
00012536
00012316
00012096
00011876
00011656
00011436
00011216
00010996
00010776
00010556
00010336
00010116
00009896
00009676
00009456
00009236
00009016
00008796
00008576
00008356
00008136
00007916
00007696
00007476
00007256
00007036
00006816
00006596
Invalid library found in /Applications/Arduino.app/Contents/Java/hardware/attoDuino/cortex-m4/libraries/Filters: /Applications/Arduino.app/Contents/Java/hardware/attoDuino/cortex-m4/libraries/Filters
00006376
00006156
00005936
00005716
00005496
00005276
00005056
00004836
00004616
00004396
00004176
00003956
00003736
00003516
00003296
00003076
00002856
00002636
00002416
00002196
00001976
00001756
00001536
00001316
00001096
00000876
00000656
00000436
00000216
00000000
Successfully downloaded to device.
```