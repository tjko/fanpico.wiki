FanPico is a generic programmable (PWM) fan controller. Altough it was initially created to be used inside a PC, it can be used for other purposes and does not necessarily require any fan PWM signals (from motherboard). It could be easily programmed to control fan speeds based on temperatures measured by one or more temperature sensors.

![fanpico-wiki-ports](https://user-images.githubusercontent.com/1075726/217723599-95495637-656c-4298-8e1f-31f7a492cc64.png)

# Connectors

Connector|Description|Notes
---------|-----------|-------
MB FAN1|Fan Signal Input from motherboard|Can be used to power FAN1 and/or FAN5 (and FanPico itself)
MB FAN2|Fan Signal Input from motherboard|Can be used to power FAN2 and/or FAN6
MB FAN3|Fan Signal Input from motherboard|Can be used to power FAN3 and/or FAN7
MB FAN4|Fan Signal Input from motherboard|Can be used to power FAN4 and/or FAN8
AUX POWER|Auxiliary Power Input|Can be used to power any of the FAN outputs (and FanPico itself)
SENSOR1|Remote Temperature Probe|K-type probe 10k or 100k nominal resistance (JST 2.5mm connector)
SENSOR2|Remote Temperature Probe|K-type probe 10k or 100k nominal resistance (JST 2.5mm connector)
FAN1|Fan Output|
FAN2|Fan Output|
FAN3|Fan Output|
FAN4|Fan Output|
FAN5|Fan Output|
FAN6|Fan Output|
FAN7|Fan Output|
FAN8|Fan Output|
Serial (TTL)|Serial Console|This is for 3.3V TTL level serial connector (not RS-232!)
SPI|I2C / SPI|Pins shared between SPI and I2C bud. Current firmware does not support SPI, but this could be used to connect I2C bus devices|

# Powering FanPico

FanPico (unit itself) can be powered from the first motherboard fan input (MB FAN1) or alternatively from the Auxiliary ("Floppy") power connector (AUX POWER).

Use jumper JP1 (Main Power) to select the power source.

## Power Consumption

FanPico typically consumes under 100mA from 12V Input.

If powering FanPico unit from the "MB FAN1" connector, it is good to budget 200mA of the available power for FanPico.

## Power Calculations



