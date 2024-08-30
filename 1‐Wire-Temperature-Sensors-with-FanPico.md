# 1-Wire Temperature Sensor Support

Starting from firmware version v1.7.0, FanPico supports some common 1-Wire Temperature Sensors (up to 8 sensors is supported simultaneously).

1-Wire Temperature sensors can be configured as "sources" to virtual sensors ([VSENSORS](https://github.com/tjko/fanpico/blob/main/commands.md#configurevsensorx-commands))


## Supported 1-Wire Sensors

Currently supported sensor models:

Device|Type|Notes
------|----|-----
DS18S20|Temperature sensor (9bit)|
DS1822|Temperature sensor (9-12bit)|
DS18B20 / MAX31820|Temperature sensor (9-12bit)|
DS1825 / MAX3826|Temperature sensor (9-12bit)|
DS28EA00|Temperature sensor (9-12bit)|


# Connecting 1-Wire Sensors to FanPico

All FanPico boards can be used with 1-Wire sensors.
Early boards don't have dedicated connector (or built-in pull-up resistor) but can be used with appropriate cable/adapter.


## Connecting 1-Wire Sensors to FanPico-0401D

This board has dedicated "1-Wire" connector for easily connecting sensors.

NOTE! Jumper (JP12) next to 1-Wire connector is used to enable built-in 4.7K pull-up resistor. This jumper should normally be installed (unless there is need to use external pull-up resistor).

![fanpico-0401d-1wire](https://github.com/user-attachments/assets/21d82806-1a52-44fd-8b5f-fddedbc0a69e)





## Connecting 1-Wire Sensors to FanPico-0804D

This board does not have dedicated 1-Wire connector, but 1-Wire sensors can be connected via pins on the "LCD (SPI)" connector.

### Connecting 1-Wire Sensors to "LCD (SPI)" connector

Pin Label|1-Wire|Notes
---------|------|-----
DC|DQ (Data)|
Vcc|Vdd|
GND|GND|
RST or BL|(Pull-Up)|1-Wire needs pull-up (4.7k) resistor between DQ and Vdd these pins can be used to 3.3V for the pull-up resistor.

![lcd_spi_connector-small](https://github.com/user-attachments/assets/6f331922-c940-4ab8-8df7-a80b738826bc)

1-Wire sensor connected via "LCD (SPI)" connector using adapter cable:
![fanpico-0804D-1wire_1](https://github.com/user-attachments/assets/957ed502-7d47-40f0-b294-6044c20ba63a)

Adapter cable (with built-in 4.7K resistor) for connecting 1-Wire sensors:
![1wire-adapter](https://github.com/user-attachments/assets/8861fa8c-d83c-40d2-b68a-1f53208fb3db)





# Configuring 1-Wire Temperature Sensors

To use 1-Wire temperature sensors,  support for 1-Wire must be enabled: ```SYS:ONEWIRE ON```


## Enabling 1-Wire Support

### Enable 1-Wire Support on FanPico-0401D

To use 1-Wire, support must be enabled:
```
SYS:ONEWIRE ON
CONF:SAVE
*RST
```

### Enable 1-Wire Support on FanPico-0804D

To use 1-Wire, SPI and Serial must be disabled in the configuration:

```
SYS:SERIAL OFF
SYS:SPI OFF
SYS:ONEWIRE ON
CONF:SAVE
*RST
```

### Enable 1-Wire Support on FanPico-0804

To use 1-Wire, Serial must be disabled in the configuration (there is no SPI support on this board):

```
SYS:SERIAL OFF
SYS:ONEWIRE ON
CONF:SAVE
*RST
```


## Identifying Connected 1-Wire Sensors

After 1-Wire support has been enabled and unit rebooted, detected 1-Wire sensors can be viewed
usign command ```SYS:ONEWIRE:SENSORS?```

For example:

```
SYS:ONEWIRE:SENSORS?
1,280dd46900000016,24.1
```


