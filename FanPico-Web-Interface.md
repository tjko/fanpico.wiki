# FanPico Web Interface

If a [Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) is installed on FanPico PCB then there is basic Web Interface available for monitoring.

<img width="500" alt="fanpico-web" src="https://user-images.githubusercontent.com/1075726/221393141-ee6234fd-86df-4fe2-ba89-3f5a4fad3a1b.png">


## Configuring WiFi

To join FanPico into a WiFi network, configure network SSID and passphrase:

```
SYS:WIFI:SSID mynetwork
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



## Automated Monitoring

Web interface provides CSV and JSON formatted status output as well, to make it easier to automate status monitoring.

### CSV Output

FanPico status in comma separated values (CSV) format returns same output as [Read?](https://github.com/tjko/fanpico/blob/main/commands.md#read) command from console.

URL: http://x.x.x.x/status.csv

For example:
```
$ curl http://192.168.1.200/status.csv
fan1,"CPU Fan",606,20.20,35.0
fan2,"Rear Exhaust",483,16.10,31.5
fan3,"unused",0,0.00,35.0
fan4,"unused",0,0.00,35.0
fan5,"Front Intake 1",519,17.30,35.0
fan6,"Front Intake 2",456,15.20,35.0
fan7,"Top Exhaust 1",474,15.80,22.8
fan8,"Top Exhaust 2",462,15.40,22.8
mbfan1,"CPU Fan",606,20.20,35.0
mbfan2,"Chassis Fan 1",483,16.10,35.0
mbfan3,"Chassis Fan 2",519,17.30,35.0
mbfan4,"Chassis Fan 3",474,15.80,35.0
sensor1,"Intake Air",23.6
sensor2,"Exhaust Air",29.0
sensor3,"RPi Pico",28.2

```


### JSON Output

FanPico status in JSON format is availabe using following URL:

URL: http://x.x.x.x/status.json


For example:
```
$ curl http://192.168.1.200/status.json
{
	"fans":	[{
			"fan":	1,
			"name":	"CPU Fan",
			"rpm":	606,
			"frequency":	20.200000763000000,
			"duty_cycle":	35
		}, {
			"fan":	2,
			"name":	"Rear Exhaust",
			"rpm":	480,
			"frequency":	16,
			"duty_cycle":	31.5000000000000
		}, {
			"fan":	3,
			"name":	"unused",
			"rpm":	0,
			"frequency":	0,
			"duty_cycle":	35
		}, {
			"fan":	4,
			"name":	"unused",
			"rpm":	0,
			"frequency":	0,
			"duty_cycle":	35
		}, {
			"fan":	5,
			"name":	"Front Intake 1",
			"rpm":	516,
			"frequency":	17.200000763000000,
			"duty_cycle":	35
		}, {
			"fan":	6,
			"name":	"Front Intake 2",
			"rpm":	450,
			"frequency":	15,
			"duty_cycle":	35
		}, {
			"fan":	7,
			"name":	"Top Exhaust 1",
			"rpm":	468,
			"frequency":	15.600000381000000,
			"duty_cycle":	22.7500000000000
		}, {
			"fan":	8,
			"name":	"Top Exhaust 2",
			"rpm":	459,
			"frequency":	15.300000191000000,
			"duty_cycle":	22.7500000000000
		}],
	"mbfans":	[{
			"mbfan":	1,
			"name":	"CPU Fan",
			"rpm":	606,
			"frequency":	20.200000763000000,
			"duty_cycle":	35
		}, {
			"mbfan":	2,
			"name":	"Chassis Fan 1",
			"rpm":	480,
			"frequency":	16,
			"duty_cycle":	35
		}, {
			"mbfan":	3,
			"name":	"Chassis Fan 2",
			"rpm":	516,
			"frequency":	17.200000763000000,
			"duty_cycle":	35
		}, {
			"mbfan":	4,
			"name":	"Chassis Fan 3",
			"rpm":	468,
			"frequency":	15.600000381000000,
			"duty_cycle":	35
		}],
	"mbfans":	[{
			"sensor":	1,
			"name":	"Intake Air",
			"temperature":	22.925205231000000
		}, {
			"sensor":	2,
			"name":	"Exhaust Air",
			"temperature":	28.996854782000000
		}, {
			"sensor":	3,
			"name":	"RPi Pico",
			"temperature":	28.244960785000000
		}]
}
```


## TLS/SSL Configuration

There is limited TLS support starting firmware v1.6.0.  In general, TLS on MQTT Client works fine. But enabling HTTPS support on the Web interface is rather slow (This would seem to be limitation due to relatively low CPU clock speed on RP2040).


### Generating Test TLS Certificate

This is short example on generating test (dummy) TLS certificate to test with.

#### Generate Private Key

First we need to generate private key.

```
$ openssl genrsa 2048 > key.pem
```

#### Generate Self-Signed Certificate

First, we need to generate CSR (Certificate Signing Request):
```
$ openssl req -new -key key.pem -out csr.pem -subj "/CN=fanpico.mydomain.com"
```


Next we create self-signed certificate using the private key and the certificate request:
```
$ openssl req -x509 -days 3650 -key key.pem -in csr.pem -out cert.pem -addext "subjectAltName=DNS:fanpico.mydomain.com"
```


#### Install Certificate

Both certificate and the matching private key must be installed on FanPico for HTTPS server to work.

##### Install Private Key

Install private key (paste contents of "key.pem" after issuing ```SYS:TLS:PKEY``` command):
```
SYS:TLS:PKEY
Paste private key in PEM format:
Private key successfully saved. (length=1679)
```

Verify that key is correct by viewing the installed key:
```
SYS:TLS:PKEY?
-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAwCAasgQqmWt+PwMlpwtCwT+pMDwoBq/3MtKtYQM2keZgnZth
cIuqUqBslnUKAOX6Rf/lpfAzc9IHsgOkykN+z5Ibh9CozqIgGlk0e0d0hH7UoDoW
EVggDckqj1kTDK6WN41RjszIAMPXke1xAk8j14+ijvNcGzDjDq/AzdsAZEbK0LtP
ZhHgZFhFSIoqDnVrMX9J1CjTucJ16EL1To56WicUTvCjFH1diaoB4iY3wnOOLreM
iOzS6knMBERONDUMCMkUPy+4YOJviYp4lnIqXySWY0uRV4yxS/FN8BBJXMrr++yC
t62ABgIYbeVnDsd2kbrXZJUq+UnmX8a7jT25UQIDAQABAoIBAQCYr+sHVvBUBW3L
vkCKRRTEaEeZofVdezNGHNDVrKwNv71BBF+oBhdSm1QxLsrIc/027GwiOIdroJul
CehJJuL9K+zdPyMpNQe2aPagkuUy92kb/Y3UMukmi51bVzsgdQ/FDnamunCoyvvj
aYTKhQLDKc/TM+0bXvrUjTD5aPciuQ8MXlYY+/0wi/6PN7k2M0suvDRbVDCmzerM
PXUWK0x2S7ZQZcC74V3ZBbD3W25CcOQaFD49+RkepdEQKzuqOj1aYFFuovOxZIuw
cNKnMFEHPD2Y8cvzYvsWv6j1Tk7skfM8HKi+F6pXkKCUbW82xdtqH/7HEmGi2gwh
GQbhM1VRAoGBAOtl2YJdbQUD02t5PdqFP+RA1D/Oh3+JWVALdB8cz5FIRVorl34x
hs7PJboiYvt2vUhAJY0qvoCNmJP6JDyx+i8zvBvLDdO5cOSiukg4UQcJMUS2F+gO
LP1Y8mMHKRbGUW+/lIqbiNxDFlqVZeDJQNFTGId3yrbAE0J35ZgNoRrnAoGBANDw
uWfxS/D2MFqrOrtnaP3bVuV+t4GNCeJ5qJclEBNuNPJ8E3EfRXdrSXc+aff8Xb+2
49K6QSk2u6PyUJxxT//xZJk5HArkY9qAmHSrGwXEuz45+Wwd6NzGka9fdbc+Nsw0
Zrrko68b/PuxTgVgQlB37YJl7vXM045crVVOr3sHAoGAO197FyidYNBwOQFhmoZV
cSrw3g8nmgF4p3ncFiTcLda+t1mbYlb3m54f8+zMboSqhVi4n/ySBDayr1A+Z5i0
c8dmwNPcbvStBt4Mgj7CITYuWRhcu0koC9atfFDICliHHdqCittkD7pUHxDjm2jn
kmSVIUYTuTiFIxS+sjVt1y0CgYEAjjdL+7QCPMFVqGFkWKrKi///5bWaslONptmo
JzjS+GbLI0HQ+e6PGfmsx71z45ejOBsEdyrPr33RuoX02IdILK3iC2kT7VYHoXJm
UwMkIYkG6hQL8ctp9NwzzWrsdQ2jvtrsEcoOn+ItECRfNsmOWbdHsrovLJ9+YCg0
0xv71YECgYBlM7pRwlBBWmzFHetCpGEnfUKBvvSlBbwsNWYtRkf0YRjPC8rLM892
gpdXoMlkMYLMjnMPB7SJRvdM8u4CU3ovX0uphjGC3QRCckFj0i2nxCWOWL+h6mEj
pG1vf+HnVutc93rHVbSetmvRj2iqlfpcBULgVaGS/rKqRdlsxzqQ6w==
-----END RSA PRIVATE KEY-----
```

##### Install Certificate

Install certificate (paste contents of "cert.pem" after issuing ```SYS:TLS:CERT``` command):
```
SYS:TLS:CERT
Paste certificate in PEM format:
Certificate successfully saved. (length=1188)
```

Verify that certificate is correct:
```
SYS:TLS:CERT?
-----BEGIN CERTIFICATE-----
MIIDQDCCAiigAwIBAgIUXUMQXF9hME7g/Tb2U9lFHkvTDCIwDQYJKoZIhvcNAQEL
BQAwHzEdMBsGA1UEAwwUZmFucGljby5taWRkbGUuZWFydGgwHhcNMjQwMTIxMDUz
MjQ5WhcNMzQwMTE4MDUzMjQ5WjAfMR0wGwYDVQQDDBRmYW5waWNvLm1pZGRsZS5l
YXJ0aDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMAgGrIEKplrfj8D
JacLQsE/qTA8KAav9zLSrWEDNpHmYJ2bYXCLqlKgbJZ1CgDl+kX/5aXwM3PSB7ID
pMpDfs+SG4fQqM6iIBpZNHtHdIR+1KA6FhFYIA3JKo9ZEwyuljeNUY7MyADD15Ht
cQJPI9ePoo7zXBsw4w6vwM3bAGRGytC7T2YR4GRYRUiKKg51azF/SdQo07nCdehC
9U6OelonFE7woxR9XYmqAeImN8Jzji63jIjs0upJzARETjQ1DAjJFD8vuGDib4mK
eJZyKl8klmNLkVeMsUvxTfAQSVzK6/vsgretgAYCGG3lZw7HdpG612SVKvlJ5l/G
u409uVECAwEAAaN0MHIwHQYDVR0OBBYEFMLXSfLwEfCXJhLG/uop+6XQufcdMB8G
A1UdIwQYMBaAFMLXSfLwEfCXJhLG/uop+6XQufcdMA8GA1UdEwEB/wQFMAMBAf8w
HwYDVR0RBBgwFoIUZmFucGljby5taWRkbGUuZWFydGgwDQYJKoZIhvcNAQELBQAD
ggEBABPPv1SQN/rBEyUAV5mUNmjL7NdkbE3K0c/Z890UC1V9bbqa0ZQSRc2agMNW
VU/L+5TrpoMe9Zg7BjOXYBU8sxU3GUWLxz6Bmcsym9pNtzz9JbHt3jh3Krzm8JeW
6Uy5Ohk3jWrDP0NI+9Fmu7nRAFWOHdSsRvkQTsA6XEmI9Z0U+0iwww+uQJ5I+mWN
S9uXL3RjSouH5vwiHo/dUFBKiPrVEOCWcuQCSvIuSIwRIe1EKY6LK6W+bq2KiIAN
Q1Wa2Mq6/tLMGlrKDdSQ9RFyTBFU5XSx6TWaBKjxtW1bPUbhsRJG+4r5amIndcV0
RI42s8CyFD1mgi6s60kfIUtKXug=
-----END CERTIFICATE-----
```

##### Reboot FanPico to Enable HTTPS Support

After installing (or updating) certificate, FanPico must be rebooted (reset) as it only checks for certificate during boot.

To reset unit use ```*RST``` command:
```
*RST
```

(alternatively reset unit using the RESET button)
