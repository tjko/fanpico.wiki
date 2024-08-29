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
![fanpico-0401D-i2c](https://github.com/user-attachments/assets/19acbaba-9e78-4791-b840-d6048440e3c2)


## Connecting I2C Sensors to FanPico-0804D

This board does not include QWIIC connector, but there is alternate pinout connector for I2C OLED module that can be used for the purpose:

![fanpico-0804d-i2c-1](https://github.com/user-attachments/assets/c8ed21db-6351-4a76-9c52-63d52b5fff68)

![fanpico-0804D-i2c-3](https://github.com/user-attachments/assets/a0e2e759-b234-4c62-9156-f00c5852a257) 
![fanpico-0804D-i2c-2](https://github.com/user-attachments/assets/52365b0d-a792-41a2-a053-311c4ba8093e)


