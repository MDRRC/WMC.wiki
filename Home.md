With some cheap components a simple Wifi based manual control can be made for the Z21 protocol. 
The NodeMcu can be programmed with the Arduino environment, you need to install support for the ESP8266 into the Arduino environment. 

![Wifi manual control](https://github.com/MDRRC/WMC/blob/master/Images/wmc.jpg)

### How to use.

The push button on D0 is the on/off button. 

### Add locs

* Make sure power off is displayed. 
* Press the push button of the pulse switch for at least 4 seconds.
* A menu appears, press button 1 to add locs.
* Turn the pulse switch to select the loc address. With the buttons adresses can be increased with 1,10,100 and 1000.  With button 0 the address can be reset to 1. 
* If address is OK, press the pulse switch button. 
* If the address turns into a red color then the address is already present in Wmc.
* Now assign functions to the buttons. Turn the pulse switch, when the function is OK press the applicable button. Button 0 can only have light. 
* To store the added loc press the push button of the pulse switch.
* To exit adding locs press the on/off button.

### Connections

| NodeMcu | Component |
| --- | --- |
| D0 | Push button to ground and 1K resistor to 3V3 supply voltage for pullup |
| D1 | CS ST7735 display|
| D2 | DC ST7735 display|
| D3 | SCL ST7735 display|
| D4 | SDA ST7735 display|
| D5 | CLK rotary switch|
| D6 | DATA rotary switch|
| D7 | Push button rotary switch|
| D8 | BL ST7735 display|
| A0 | Analog input for function switches, see below.|

### Used librarys
* [Event-master](https://github.com/MDRRC/Event-master) for events.
* [Z21 Slave](https://github.com/MDRRC/Z21Slave) for Z21 protocol.
* [Bounce2](https://github.com/thomasfredericks/Bounce2) for debouncing a switch.
* [Adafruit-ST7735-Library](https://github.com/adafruit/Adafruit-ST7735-Library) to control the display.
* [WmcTft](https://github.com/MDRRC/WmcTft) for graphics within the Wmc application.
* [Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) for graphic control of the display.
* [LocLib](https://github.com/MDRRC/LocLib) for handling locomotive data within the Wmc application.


