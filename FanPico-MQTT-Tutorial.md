
# FanPico MQTT Client

FanPico has MQTT Client (starting from firmware version 1.6.0) that can send periodic status updates to a MQTT broker.
There is also support to subscribe a "command" topic to receive commands.


## FanPico MQTT with adafruit.io

This is short tutorial on setting up FanPico to work with Adafruit MQTT Server (io.adafruit.com).

<img width="832" alt="Screenshot 2023-12-30 at 21 05 32" src="https://github.com/tjko/fanpico/assets/1075726/1f2148df-20b0-4653-b9a9-3650ba72b381">


### Create (free) Adafruit account

First, head to [io.adafruit.com](https://io.adafruit.com/) and sign up for a free account.


### Obtain MQTT Credentials

Next, we need to obtain MQTT login and password so that FanPico can connect to MQTT broker.

<img width="1377" alt="adafruit_menubar" src="https://github.com/tjko/fanpico/assets/1075726/9e2bfb0b-4490-4ff7-9ad2-6402d65accbe">

Click the yellow key icon on the tool bar to obtain "IO Key".  Username is your adafruit user ID and the "active key" is the password you need.

<img width="687" alt="adafruit_iokey" src="https://github.com/tjko/fanpico/assets/1075726/f8278405-3efd-41a5-98b2-8427b5c83d76">


### Configure MQTT Server and Credentials

Now we can configure MQTT server on our FanPico unit:

```
SYS:MQTT:SERVER io.adafruit.com
SYS:MQTT:USER username
SYS:MQTT:PASS aio_XXXXXXXXXXXXXXXXXXXXXXXX
```

### Configure Topics

Next we need to decide what data to send to MQTT server and how often.

#### Temperature Sensors

Our FanPico has _sensor1_ setup to measure intake air temperature and _sensor2_ setup to measure exhaust air temperature.

We'll want to monitor all sensors, we'll configure _MQTT topic_ for temperature sensors and enable sending temperature updates to MQTT servers every 60 seconds:
```
SYS:MQTT:TOPIC:TEMP username/feeds/fanpico_temp%d
SYS:MQTT:INT:TEMP 60
SYS:MQTT:MASK:TEMP 1-3
```

"%d" in the topic name will be substituted with the sensor number.  And "MASK" is used to specify which sensors should send updates (default is none).

#### Fan Speeds

Next we configure _FAN1_, _FAN2_, and _FAN5_ ports to send current fan RPM data periodically to MQTT server.

```
SYS:MQTT:TOPIC:FANRPM username/feeds/fanpico_fan%d_rpm
SYS:MQTT:INT:FANRPM 60
SYS:MQTT:MASK:FANRPM 1-2,5
```

#### Motherboard Fan Speed Signals

Next we configure _MBFAN1_ port to send PWM (duty cycle) that motherboard is sending).

```
SYS:MQTT:TOPIC:MBFANPWM username/feeds/fanpico_mbfan%d_pwm
SYS:MQTT:INT:MBFANPWM 60
SYS:MQTT:MASK:MBFANPWM 1
```

#### General Status and Command Topics

Next we configure topic names for periodic status updates (in JSON) format as well as command and response topics for
sending commands to FanPico.

```
SYS:MQTT:TOPIC:STATUS username/feeds/fanpico_status
SYS:MQTT:INT:STATUS 600
SYS:MQTT:TOPIC:COMMAND username/feeds/fanpico_cmd
SYS:MQTT:TOPIC:RESPONSE username/feeds/fanpico_response
```

### Save Configuration and Reset

Next we save configuration changes and reset the unit to get it to enable MQTT client.

```
CONF:SAVE
*RST
```

### Check Feeds

After few minutes, we should start seeing data in the *Feeds* section in io.adafruit.com web interface:

<img width="1034" alt="Screenshot 2023-12-30 at 20 48 23" src="https://github.com/tjko/fanpico/assets/1075726/8357449f-b03f-43a2-9341-bb65ed9d4b6a">


### Create DashBoard

After we have data feeding into adafruit.io, we can create dashboards from our data.

For example, here is simple dashboard that uses the motherboard (MBFAN1) PWM signal to display a gauge and two line graphs
for FAN RPM signals and the Temperature signals:

<img width="1324" alt="adafruid_dashboard" src="https://github.com/tjko/fanpico/assets/1075726/fc39afa6-01f5-4723-8402-80f35649fc9d">
