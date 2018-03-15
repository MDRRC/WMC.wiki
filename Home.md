With some cheap components a simple Wifi based manual control can be made for the [Z21 protocol](http://www.z21.eu/en). It is possible to control locomotives and turnouts (accesory decoders). 
The NodeMcu can be programmed with the Arduino environment, you need to install support for the ESP8266 into the Arduino environment. (BTW, use at own risk!!!!). The display is a 128*128 pixel ST7735 LCD. 

The WMC is not (yet) tested with a [Roco ](http://www.roco.cc/en/home/index.html)(z)/Z21 Wifi command station, only with 

 * [MDRRC-II](http://members.home.nl/robert.evers/mdrrc2.htm)
 * [DIY Z21 Emulator](https://www.gscalecentral.net/threads/diy-emulator-of-z21-command-station-based-on-arduino-for-20.305794/). 
 * [DigiKeys DR 5000](https://www.digikeijs.nl/dr5000adj-dcc-multi-bus-centrale.html)

![Wifi manual control](https://github.com/MDRRC/WMC/blob/master/Images/wmc.jpg)

### How to use.

First program the SSID (Wifi) name, Wifi password and the Z21 control IP address using the command line interface, see below. 

The push button on D0 is the on/off button. 

 * If the power is on turn the pulse switch left/right to control the speed of the selected locomotive.
 * Short press of pulse switch is stop.
 * Long press of pulse switch is revert direction.
 * Pressing one of the functions buttons toggles the programmed function.
 * By pressing S5 the turnout mode is entered.
 * To select another locomotive push and turn the pulse switch to select a programmed locomotive.
 * If a selected loc is already in use by another device the loc symbol on the screen will turn yellow. 

### Turnout mode

 * Press buttons S0..S3 to increase the address or turn the pulse switch.
 * Press S4 or S5 to control the direction of the turnout. 
 * Short press on pulse switch button is reset turnout address to 1. 
 * Normal press on pulse switch is back to locomotive control. 

### Add locs

* Make sure power off is displayed. 
* Press the push button of the pulse switch for at least 4 seconds.
* A menu appears, press button 1 to add locs.
* Turn the pulse switch to select the loc address. With the buttons adresses can be increased with 1,10,100 and 1000.  With button 0 the address can be reset to 1. 
* If address is OK, press the pulse switch button. 
* If the address turns into a red color then the address is already present in Wmc.
* Now assign functions to the buttons. Turn the pulse switch, when the function is OK press the applicable function buttonbutton. Button 0 can only have light. 
* To store the added loc press the push button of the pulse switch.
* To exit adding locs press the on/off button.

### Change functions

 * From the menu select change.
 * Push and turn pulse switch to select the locomotive.
 * Turn the pulse switch to the desired function.
 * Press the applicable function button. 
 * Press the switch of the pulse switch to store the data.
 * The loc address will turn yellow inidicating the change is stored. 
 * To exit changing functions of locs press the on/off button.

### Delete a loc.

 * From the menu select delete.
 * Press and turn the pulse switch to select the locomotive to be removed.
 * Press the pulse switch button to remove the loc. 
 * To exit delecting locs press the on/off button.

### Command line interface.
Instead of pushing and turning to add locs it can also be performed with a command line interface. Also the command line interface allows you to 
* Delete a loc
* Change assingned functions to buttons of a loc. 
* Set SSID (Wifi) name
* Set Wifi password 
* Set IP address if the Z21 control to connect to
* Switch between static and dynamic IP address of the WMC itself. When in static mode you need to enter the ip address of the WMC, the gateway address and the subnet mask. 

With [Putty](http://www.putty.org/) or [Realterm](https://sourceforge.net/projects/realterm/) as example, open the serial port of the NodeMcu, baudrate 115200. Type help to get an overview of the commands. 


### Connections

| NodeMcu | Component |
| --- | --- |
| D0 | Push button to ground and 1K resistor to 3V3 supply voltage for pullup |
| D1 | DC ST7735 display|
| D2 | RES ST7735 display|
| D3 | SCL ST7735 display|
| D4 | SDA ST7735 display|
| D5 | CLK rotary switch|
| D6 | DATA rotary switch|
| D7 | Push button rotary switch|
| D8 | CS ST7735 display|
| A0 | Analog input for function switches, see below.|

![Analog switches](https://github.com/MDRRC/WMC/blob/master/Images/analog_switches.jpg)

### Used librarys
* [WmcStm](https://github.com/MDRRC/WmcStm) the state machine of the application.
* [TinyFsm](https://github.com/digint/tinyfsm) for state machine framework.
* [Z21 Slave](https://github.com/MDRRC/Z21Slave) for Z21 protocol.
* [Bounce2](https://github.com/thomasfredericks/Bounce2) for debouncing a switch.
* [Adafruit-ST7735-Library](https://github.com/adafruit/Adafruit-ST7735-Library) to control the display.
* [WmcTft](https://github.com/MDRRC/WmcTft) for graphics within the Wmc application.
* [Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) for graphic control of the display.
* [LocLib](https://github.com/MDRRC/LocLib) for handling locomotive data within the Wmc application.


