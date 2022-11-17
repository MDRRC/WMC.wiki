With some cheap components a simple Wifi based manual control can be made for the [Z21 protocol](http://www.z21.eu/en). It is possible to 
* Control speed, direction and functions of locomotives.
* Set turnouts (accesoiry decoders). 
* Program CV's of locomotive decoders (Programming track and Programming On Main).

The NodeMcu can be programmed with the Arduino environment, you need to install support for the ESP8266 into the Arduino environment. 
The ESP8266 can also be programmed directly using the generated bin file, how see [here.](https://github.com/MDRRC/WMC/blob/master/Hardware/WMC.pdf) (BTW, use at own risk!!!!). 

The display is a [128*128 pixel ST7735 LCD.](https://github.com/MDRRC/XMC/blob/master/Doc/display.JPG) A dutch language manual is located [here](https://github.com/MDRRC/WMC/blob/master/Hardware/Beschrijving%20werking%20WMC%20NL.pdf) and created by [Paul.](http://www.paulspage.nl/). A German language description can also be found on [Pauls homepage](http://www.paulspage.nl/WMC%20DE/WMC%20DE.html)

The WMC is not (yet) tested with a 

 * [Roco ](http://www.roco.cc/en/home/index.html)(z)/Z21 Wifi command station

Does not work (yet) with

 * [RocRail wmz21](https://wiki.rocrail.net/doku.php?id=roco:roco-wmz21-en)

Only with 

 * [MDRRC-II](http://members.home.nl/robert.evers/mdrrc2.htm)
 * [DIY Z21 Emulator (CV / POM not tested)](https://www.gscalecentral.net/threads/diy-emulator-of-z21-command-station-based-on-arduino-for-20.305794/). 
 * [DigiKeys DR 5000 (CV / POM not tested)](https://www.digikeijs.nl/dr5000adj-dcc-multi-bus-centrale.html). 
   * Set the decoder steps to 28 in the DR5000 of the locomotive(s) to be controlled with WMC to to have a workable speed control, seems de DR5000 has 128 speed steps as default for a locomotive.


![Wifi manual control](https://github.com/MDRRC/WMC/blob/master/Images/wmc_locname.jpg)

![Wifi manual control](https://github.com/MDRRC/WMC/blob/master/Images/wmc_back.PNG)

### How to use.

First program the SSID (Wifi) name, Wifi password and the Z21 control IP address using the command line interface, see below. 

The push button on D0 is the on/off button. 

 * If the power is on turn the pulse switch left/right to control the speed of the selected locomotive.
 * Short press (~200msec) and release of pulse switch is stop of locomotive or if the speed of the locomotive is zero change direction.
 * Normal press (~1sec) and release of pulse switch is revert direction of locomotive.
 * Long press (> 3sec) and release of pulse switch is POM programming mode for locomotives.
 * Pressing one of the functions buttons toggles the programmed function when the button is released.
 * By pressing S5 and releasing it the turnout mode is entered.
 * To select another locomotive push and turn the pulse switch to select a programmed locomotive.
 * If a selected loc is already in use by another device the loc symbol on the screen will turn yellow. 

### Turnout mode

 * Press buttons S0..S3 to increase the address or turn the pulse switch.
 * Press S4 or S5 to control the direction of the turnout. 
 * Short press on pulse switch button is reset turnout address to 1. 
 * Normal press on pulse switch is back to locomotive control. 

### Add locs

* Make sure power off is displayed. 
* Press the push button of the pulse switch for at least 3 seconds and release it.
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
 * turn the pulse switch to select the locomotive to be removed.
 * Press the pulse switch button >1 seond and release it to remove the loc. 
 * To exit delecting locs press the on/off button.

### Program CV's on programming track

 * From the menu select 4 CV Prog.
 * Turn the pulse switch to change CV number and/or press buttons 1 .. 3 to increase value.
 * To reset CV number press button 0.
 * After entering CV number press > 1sec on pulse switch push button (and release), value will be read.
 * After CV value is read turn pulse switch to change CV number and/or press buttons 1 .. 3 to increase value.
 * To reset CV value press button 0.
 * After entering CV value press > 1sec on pulse switch push button (and release), value will be written.
 * Short press results in going back from CV value to CV number or when entering CV number to main menu. 
 * Pushing power button while entering CV number or CV value results in going back to main menu. 

### Program CV's using POM
 * Procedure is the same as above, but the locomotive added needs to be entered first.
 * The cv value will NOT be read.
 * When the central command is active, CV's using POM can be changed by pressing the rotatry swiotch >3 seconds and release it. The POM screen will appear allowing changing CV's of a specefic loc on the main track.

### Command line interface.
The (simple) command line interface allows you to 
* Add a loc.
* Add or change the name of a locomotive, maximum length 10 characters.
* Delete a loc.
* Change assigned functions to buttons of a loc. 
* Set SSID (Wifi) name.
* Set Wifi password.
* Set IP address if the Z21 control to connect to.
* Switch between static and dynamic IP address of the WMC itself. When in static mode you need to enter the ip address of the WMC, the gateway address and the subnet mask. 

With [Putty](http://www.putty.org/) or [Realterm](https://sourceforge.net/projects/realterm/) as example, open the serial port of the NodeMcu, baudrate 115200. Type **help** to get an overview of the commands. 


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

Schematic see [here.](https://github.com/MDRRC/WMC/blob/master/Hardware/wmc_schematic.pdf)

### Used librarys
* [WmcStm](https://github.com/MDRRC/WmcStm) the state machine of the application.
* [TinyFsm](https://github.com/digint/tinyfsm) for state machine framework.
* [Z21 Slave](https://github.com/MDRRC/Z21Slave) for Z21 protocol.
* [Bounce2](https://github.com/thomasfredericks/Bounce2) for debouncing a switch.
* [Adafruit-ST7735-Library](https://github.com/adafruit/Adafruit-ST7735-Library) to control the display.
* [WmcTft](https://github.com/MDRRC/WmcTft) for graphics within the Wmc application.
* [Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) for graphic control of the display.
* [LocLib](https://github.com/MDRRC/LocLib) for handling locomotive data within the Wmc application.
* [WmcCv](https://github.com/MDRRC/WmcCv) for changing CV's. 

### Sloeber settings
I use [Sloeber](https://eclipse.baeyens.it/) to code, compile and flash. The settings I use are shwon in image below (COM port may be different).
![Sloeber settings](https://github.com/MDRRC/WMC/blob/master/Images/sloeber_settings.JPG).


