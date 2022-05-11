# Getting Started with LAT8266

This library is intended to be used alongside the ArduinoIDE and it's libraries, but of course it can be compiled separately, although it requires some external libraries (see "depends"-section in library.properties).
## ArduinoIDE

To import this library, [download](https://github.com/Elec42/LAT8266/releases/latest) the latest release of the **LAT8266.zip** file and add it to the ArduinoIDE under *"Sketch->Include Library->Add .ZIP Library..."*.

## Hello World
After including the library, there will be an object called "LAT". You **can** and **should** only use this object and not create another instance of the class. Now compile and flash the script examples/helloWorld/helloWorld.ino and open the Serial Monitor. Here, you should change the BAUD rate to **115200** and the line ending to **Both NL & CR**. Try sending "LAT": If you receive "OK", everything is working. If you can't see anything, please refer to [[Error-Codes and Issues]].