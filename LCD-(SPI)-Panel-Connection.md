Starting firmware version 1.4.0 Fanpico-0804D boards support SPI LCD displays via J18 connector.


![fanpico-lcd](https://user-images.githubusercontent.com/1075726/224467794-4a5c8102-40c6-4411-8a23-c39830d36bcd.jpg)

# Supported Displays

Currently only 320x240 (or 240x320) resolution displays are supported. (Support for larger resolutions shouldn't be difficult to add)

LCD Controller (Chip)|Notes
---------------------|-----
ILI9341|Tested ok.  ("SYS:DISP lcd=ILI9341,rotate=90")
ILI9342|Not tested. ("SYS:DISP lcd=ILI9342")
ST7789|Not tested. ("SYS:DISP lcd=ST7789,rotate=90")



# SPI Display Connection

NOTE! When using SPI connector OLED display connector and Serial TLL connector cannot be used as I2C/UART share same pins as the SPI on connector J18.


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

