# FanPico Web Interface

If a [Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) is installed on FanPico PCB then there is basic Web Interface available for monitoring.

<img width="481" alt="fanpico-web" src="https://user-images.githubusercontent.com/1075726/219933770-fadb9045-8ba3-4ccc-93eb-2f30e0d09079.png">


## Configuring WiFi

To join FanPico into a WiFi network, configure network SSID and passphrase:

```
SYS:WIFI:SSD mynetwork
SYS:WIFI:PASS mypassword
```

### Manual Network Settings
By default FanPico will use DHCP for obtaining IP address and other network settings.
So normally there is no need to manually configure network settings.

To manually configure static network settings, configure IP, Netmask, and Gateway.

For example:
```
SYS:WIFI:IP 192.168.1.42
SYS:WIFI:NETMASK 255.255.255.0
SYS:WIFI:GATEWAY 192.168.1.1
```

### Test Network Settings

After WiFi is configured save configuration and reset the unit:
```
CONF:SAVE
*RST
```

Then wait for unit to reboot (and give it few seconds to connect to network).

We can use [SYS:WIFI:STAT?](https://github.com/tjko/fanpico/blob/main/commands.md#systemwifistatus) command to check if FanPico is now successfully connected to network:
```
SYS:WIFI:STAT?
1,192.168.1.200,255.255.255,0,192.168.1.1
```

When connected to network first field returned should be "1" (see command description for list of possible status codes).



## 