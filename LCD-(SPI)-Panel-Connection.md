Starting firmware version 1.4.0 Fanpico-0804D boards support SPI LCD displays via J18 connector.


![fanpico-lcd](https://user-images.githubusercontent.com/1075726/224467794-4a5c8102-40c6-4411-8a23-c39830d36bcd.jpg)

# Supported Displays

Currently only 320x240 (or 240x320) resolution displays are supported. Larger screens should work but whole display is not used (support for larger resolutions shouldn't be difficult to add)

LCD Controller (Chip)|Resolution|Notes
---------------------|----------|-----
ILI9341|240x320|Tested ok.  ("SYS:DISP lcd=ILI9341,rotate=90")
ILI9342|320x240|Not tested. ("SYS:DISP lcd=ILI9342")
ST7789|240x320|Not tested. ("SYS:DISP lcd=ST7789,rotate=90")
ILI9486|320x480|Not tested.
HX8357|320480|Not tested.


# Configure LCD Display

By default I2C bus (for OLED display) TTL Serial (UART) are active. Since SPI shares pins with I2C and UART those connectors cannot be used when there is LCD Display connected to connector J18.

To configure LCD Display we must activate SPI mode (this explicitly disables I2C and UART) and configure the type of LCD panel that is connected.

For example to use generic ILI9341 based LCD module following:
```
SYS:SPI 1
SYS:DISP lcd=ILI9341,rotate=90
CONF:SAVE
*RST
```




# SPI Display Connection

NOTE! When using SPI connector, OLED display connector(s) and Serial TLL connector cannot be used at the same time, since I2C/UART share same pins as the SPI on connector J18.


J18 Pin|LCD Panel Pin|Description
-------|-------------|-----------
1|DC|Data/Command selector pin 
2|Vcc / Vin|3.3V DC power for the LCD display
3|SCK|SPI Clock Input pin
4|MOSI|SPI Microcontroller Out Serial In pin
5|CS|SPI Chip Select
6|GND|Ground
7|LED / BL|Display Backlight
8|RST|Display Reset

NOTE current PCBs only have 6-pin connector (future ones are planned to include 8-pin connector). When using SPI LCD panel on current boards it may be necessary connect Vcc (pin 2) to RST and LED pins on the LCD display (unless display has built-in pull up resistors on those pins).


![j18-connector2](https://user-images.githubusercontent.com/1075726/224468892-fb65200d-ba83-430b-a406-063a40dbc61c.jpg)

