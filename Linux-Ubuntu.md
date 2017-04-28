# Linux Ubuntu

Instructions for utilizing the Arduino IDE 1.8.* on Linux Ubuntu 16.*

More detailed instructions will be coming soon...rough details are provided for now.  You will need **root** or **sudo** access to accomplish these tasks.

## Installation

Download the latest Arduino IDE.  Do not bother with the pre-packaged version which seems to be 1.0.5.  Everything is included with the Arduino IDE 1.8.2 download (avr-gcc, java, etc).

Add a regular user of the IDE to the dialout group to enable use of the serial ports for flashing updates.

`usermod -a -G dialout {username}`

Download the Attoduino-master.zip and install into the ~/hardware.  Recommended as attoduino/cortex-m4.   See details in boards.txt and platforms.txt (coming soon).   In a nutshell, the compiler.path=/usr/bin and you need to create a companion tools.sflashlnx set of commands.

`cp sflash-mac sflash-lnx; cd sflash-lnx; make clean; clean`

Need to install the gcc-arm-none-eabi native package for cross compiling for the arm chip.   The pre-packaged compiler works fine.  You will also need the rfcomm program contained in the **bluez** package for bluetooth management.

`apt-get install gcc-arm-none-eabi bluez`

## Bluetooth and Serial port management

Unfortunately, you will need root to establish a port connection.    Here are the general steps involved.
1. Pair the device using Bluetooth.  The GUI is fine.  You will note that it will connect and then disconnect.  This is ok.  The attoDuino deliberately wants to disconnect if no activity is present.   You can see this using a tool called **btmon**.
2. Find the mac address of the device: `bt-device -l`
3. Use the rfcomm command in the bluez package to bind the bluetooth device to a serial port.  `rfcomm bind 0 ma:ca:dd:re:ss`
4. You may also disconnect the serial port at anytime: `rfcomm release ma:ca:dd:re:ss`

This should create a serial port device at /dev/rfcomm0.

## Arduino IDE

Before starting the IDE, edit ~/.arduino15/preferences.txt.   If this file does not exist, run the IDE briefly and then quit.  

Make this change in the preferences.txt, save and start the IDE.
```
serial.port=/dev/rfcomm0
```

The IDE will not show this port as being available.  You can ignore that.  It should still show at the bottom of the IDE.

Be sure to select the correct Board!

## Flash

This is the tricky part.   Place the Attoduino into flash mode.  This is indicated when the LED is solid blue.  This is achieved by powering up holding the right button (power port is facing you) or holding the left button while pressing the right button.  

If you have done nothing else to the serial port, you should be able to **Upload** the compiled sketch to the Attodunino.  You may need to retry a couple times.   If this fails, use **rfcomm** to release and re-bind to the serial port and place the Attoduino into flash mode.  The **sflash** program is very particular on what it wants to see as a response from the Attoduino.  

NOTE: The Attoduino does not need to be **connected** at the time of upload.  If you watch **btmon**, you will see that once anything is sent to /dev/rfcomm0 this causes the device to re-connect.  This must be a power saving feature of the Attoduino.  In watching **btmon** it often says that the remote device has closed the connection.

Once the program is flashed to the Attoduino, you can then use the serial port in a python script to send/receive data from the serial port.  After doing so, you will need to use the **rfcomm** command to reset the port before you can re-flash an update.

# References

This would not have been possible without the efforts of a blogger (Taki's Blog) that tried this some time ago.
* http://blog.bogiatzoules.de/2015/05/02/attoduino-arduino-1-6-x-and-linux/
* http://blog.bogiatzoules.de/2015/07/20/finally-attoduino-connected-with-linux/

Other useful links:
* http://playground.arduino.cc/Learning/ArduinoBT-Ubuntu
* Original master: https://github.com/JonHub/attoDuino
* Kickstarter: https://www.kickstarter.com/projects/1756272518/attoduino-turbocharged-wireless-arduino-compatible 