# I2C Temperature Sensor Support

Starting from firmware version v1.7.0, FanPico supports some common I2C Temperature Sensors (up to 8 sensors is supported simultaneously).


## Supported Sensors

Currently supported sensor types/models:

Manufacturer|Sensor Model/Type|Description|Notes
------------|-----------------|-----------|-----
Analog Devices|ADT7410|16bit, 0.5C accuracy|Adafruit Stemma QT module tested.
ASAIR|AHT1x (AHT10, AHT11, ...)||Generic "no name" ATH10 module tested.
ASAIR|AHT2x (AHT20, AHT21, ...)||Generic "no name" AHT21 module tested.
AMS|AS621x (AS621x series)|AS6212 0.2C, AS6214 0.4C, AS6218 0.8C|Sparkfun QWIIC module tested.
Bosch|BMP180|16bit, 0.5C accuracy|Generic "no name" module tested.
Bosch|BMP280|20bit, 0.5C accuracy|Generic "no name" module tested.
Infineon|DPS310|24bit, 0.5C accuracy|Adafruit Stemma QT module tested.
Microchip|MCP9808|13bit, 0.25C accuracy|Adafruit module tested.
NXP|PCT2075|11bit, 1C accuracy|Generic "no name" module tested.
STMicroelectronics|STTS22H|16bit, 0.5C accuracy|Sparkfun QWIIC module tested.
Texas Instruments|TMP102|12bit, 2C accuracy|Sparkfun QWIIC module tested.
Texas Instruments|TMP117|16bit, 0.1C accuracy|Adafruit Stemma QT module tested.


# Connecting I2C Sensors to FanPico

FanPico boards that have I2C connectors can be used with I2C Temperature sensors.
(early board "0804" does not have I2C pins available, but later boards support I2C sensors).


## Connecting I2C Sensors to FanPico-0401D

This board has dedicated "QWIIC" connector for easily connecting sensors from SparkFun (QWIIC) or Adafruit (Stemma QT).


## Connecting I2C Sensors to FanPico-0804D

This board does not include QWIIC connector, but there is alternate pinout connector for I2C OLED module that can be used for the purpose:




