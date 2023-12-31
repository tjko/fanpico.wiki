
# FanPico MQTT Client

FanPico has MQTT Client (starting from firmware version 1.6.0) that can send periodic status updates to a MQTT broker.
There is also support to subscribe a "command" topic to receive commands.


## FanPico MQTT Client with adafruit.io

This is short tutorial on setting up FanPico to work with Adafruit MQTT Server (io.adafruit.com).
This covers configuring FanPico to connect to Adafruit MQTT broker and to send periodic status updates and then creating
a simple dashboard from the data.

<img width="828" alt="dashboard sample" src="https://github.com/tjko/fanpico/assets/1075726/e86cb9e2-51e0-49a7-afac-1d672715c7b7">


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

<img width="1034" alt="feeds" src="https://github.com/tjko/fanpico/assets/1075726/8357449f-b03f-43a2-9341-bb65ed9d4b6a">


### Create a DashBoard

After we have data feeding into adafruit.io, we can create dashboards from our data.

Under Dashboards menu, click "New Dashboard" button:

<img width="197" alt="new dashboard" src="https://github.com/tjko/fanpico/assets/1075726/465fe349-d60b-4a0b-8b51-0bbbd712ad3c">


For example, here is simple dashboard that uses the motherboard (MBFAN1) PWM signal to display a gauge and two line graphs
for FAN RPM signals and the Temperature signals:

<img width="1324" alt="fanpico_dashboard" src="https://github.com/tjko/fanpico/assets/1075726/fc39afa6-01f5-4723-8402-80f35649fc9d">


### Sending Commands

When *command* topic is configured on FanPico, it will subscribe to that topic and wait for commands.
By default only "WRITE" commands are allowed, but if ```SYS:MQTT:SCPI ON``` has been issued then any SCPI commands will be accepted.

#### Create Command Topic

Go to "Feeds" menu and click "New Feed" button to create the command topic (feed):

<img width="999" alt="new feed" src="https://github.com/tjko/fanpico/assets/1075726/1de5fd6e-8948-4d2c-b16f-984186d1a487">

Create feed with the command topic name ("fanpico_cmd"):

<img width="606" alt="create feed" src="https://github.com/tjko/fanpico/assets/1075726/5084b614-0648-48cd-9be3-1510411ab141">


#### Send Command
After command feed (topic) has been created go to the feed by clicking it in the list of feeds under "Feeds" menu.

Use the "Add Data" button to send commands:

<img width="832" alt="add data" src="https://github.com/tjko/fanpico/assets/1075726/d0794935-48c1-493c-aac9-46fedbf4d34d">

As a test we can update virtual sensor temperature using "WRITE:VSENSOR 42.0":

<img width="618" alt="send command" src="https://github.com/tjko/fanpico/assets/1075726/d8d309ca-8bd3-4631-b415-461847789112">


#### Check Command Result

Since we earlier configured a "response topic", FanPico will send responses to commands it receives. (If no response topic is configured then unit won't respond to commands, but will still execute them if they're allowed).

Go to the "fanpico_response" feed:

<img width="830" alt="response feed" src="https://github.com/tjko/fanpico/assets/1075726/cc2118e3-2621-4d5e-9f18-4262d6a4ee8b">


Check latest response by clicking the "View" link:

<img width="807" alt="response message" src="https://github.com/tjko/fanpico/assets/1075726/90b89da1-55f7-4b3c-9f1e-5d3b461e4be3">
