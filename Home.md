![Wifi manual control](https://github.com/MDRRC/WMC/blob/master/Images/wmc.jpg)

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


