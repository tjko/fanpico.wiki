FanPico supports creating custom themes for the LCD screen (starting from firmware version 1.4.0).

# How Themes Work

A theme for FanPico consists of background image and description of fields to be drawn on top of the background image.
Fields on the screen are either static labels (fan names, sensor names, etc..) that are drawn once and active fields that update continuously (RPM values, PWM percentage, etc..).

For each field to be displayed on the screen following attributes are needed:
- Field type (FAN, MBFAN, SENSOR, UPTIME, TIME, DATE, DATE_TIME, IP, MODEL, VERSION, ...)
- Field data type (LABEL, RPM, PWM, TEMP, OTHER)
- Screen coordinates (x and y) for the field
- Foreground color (RGB565 value)
- Background color (RGB565 value)
- Font type (FONT_6x8, FONT_8x8, FONT_12x16, FONT_16x16, FONT_16x32)

Examples of the theme descriptions can be found in (.h files) under directory src/themes/

## Background Image

Background image is either in 320x240 or 480x320 resolution image. Image must be a 8-bit BMP (Windows Bitmap) file (ideally with RLE compression to save firmware file space).

### Example Backgrounds

Here are the current default theme backgrounds (themes are different between 320x240 and 480x320 resolution at the moment):

*320x250 resolution:*

![320x240 default theme](https://github.com/tjko/fanpico/blob/main/src/themes/default-320x240.png)

*480x320 resolution:*

![480x320 default theme](https://github.com/tjko/fanpico/blob/main/src/themes/default-480x320.png)







