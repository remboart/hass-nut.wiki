# Home Assistant with NUT UPS tools


![APC UPS](https://github.com/remboart/hass-nut/blob/home-assistant/Schermafdruk.png)




## NUT installatie kort (Ubuntu)


sudo nano /etc/network/interfaces  # Zorg dat er een statisch ip ingesteld is.

auto loauto lo
iface lo inet loopback
 
auto eth0
iface eth0 inet static
address 192.168.0.101
gateway 192.168.0.1
netmask 255.255.255.0
dns-nameservers 8.8.8.8 8.8.4.4

sudo reboot now

lsusb      # Controle of de usb aansluiting van de ups goed word herkend.
sudo su
apt-get update
apt-get upgrade
apt-get install nut-client nut-server

Pas de configuratie bestanden aan en reboot. NUT start automatisch mee op.
Troubleshooting:
sudo upsdrvctl start    # Test the UPS driver by running it.
sudo systemctl status nut-server.service   # start, restart, stop
sudo systemctl status nut-client.service
Processen die automatisch gestart dienen te worden:
ps -ef | grep ups
nut        522     1  0 17:31 ?        00:00:34 /lib/nut/usbhid-ups -a eaton
nut        524     1  0 17:31 ?        00:00:00 /lib/nut/upsd
root       526     1  0 17:31 ?        00:00:00 /lib/nut/upsmon
nut        527   526  0 17:31 ?        00:00:00 /lib/nut/upsmon
pi         688   574  0 18:52 pts/1    00:00:00 grep --color=auto ups




## NUT op Raspberry pi


sudo nano /etc/dhcpcd.conf
and at the bottom of the file we add interface eth0 for the onboard NIC and it's static values:
interface eth0
static ip_address=x.x.x.x

static routers=y.y.y.y    # Gateway
static domain_name_servers=8.8.8.8 8.8.4.4    # dns
sudo reboot
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install nut-client nut-server
lsusb
Bus 001 Device 004: ID 0463:ffff MGE UPS Systems UPS
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp.
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Ensure that usbutils is installed so we can use lsusb to get some info from the UPS, else:
sudo apt-get install usbutils
sudo nano /etc/nut/ups.conf
[eaton]
        driver = usbhid-ups
        port = auto
        desc = "Eaton UPS"
and save (CTRL+X, then Y)
sudo nano /etc/nut/upsd.conf
LISTEN 127.0.0.1 3493
LISTEN 192.168.2.x 3493   # gewenste netwerkkaart ip

sudo nano /etc/nut/upsd.users and adding the following:
[admin]
        password = youradmpass
        actions = SET
        instcmds = ALL
[upsmon_local]
        password  = local_pass
        upsmon master
[upsmon_remote]
        password  = remote_pass
        upsmon slave
sudo nano /etc/nut/upsmon.conf
MONITOR friendly_name@localhost 1 upsmon_local local_pass master
sudo nano /etc/nut/nut.conf
MODE=netserver
sudo systemctl status nut-server.service
sudo systemctl status nut-client.service
reboot the Raspberry Pi and confirm that the services has started automatically:
ps -ef | grep ups
nut        522     1  0 17:31 ?        00:00:34 /lib/nut/usbhid-ups -a eaton
nut        524     1  0 17:31 ?        00:00:00 /lib/nut/upsd
root       526     1  0 17:31 ?        00:00:00 /lib/nut/upsmon
nut        527   526  0 17:31 ?        00:00:00 /lib/nut/upsmon
pi         688   574  0 18:52 pts/1    00:00:00 grep --color=auto ups
upsc eaton
Init SSL without certificate database
battery.charge: 100
battery.runtime: 3953
battery.type: PbAc
device.mfr: EATON
device.model: 5E 1100i
device.type: ups
driver.name: usbhid-ups
driver.parameter.pollfreq: 30
driver.parameter.pollinterval: 2
driver.parameter.port: auto
driver.version: 2.7.2
driver.version.data: MGE HID 1.33
driver.version.internal: 0.38
input.voltage: 231.0
outlet.1.status: on
outlet.desc: Main Outlet
outlet.id: 1
outlet.switchable: no
output.frequency: 49.9
output.frequency.nominal: 50
output.voltage: 232.0
output.voltage.nominal: 230
ups.beeper.status: enabled
ups.delay.shutdown: 20
ups.firmware: 01.04.0018
ups.load: 5
ups.mfr: EATON
ups.model: 5E 1100i
ups.power.nominal: 1100
ups.productid: ffff
ups.start.battery: yes
ups.status: OL CHRG
ups.timer.shutdown: -1
ups.vendorid: 0463
upsc eaton@192.168.2.x
Now you can continue adding NUT-clients on your network, and on the clients set nut.conf MODE=netclient and upsmon.conf to:
MONITOR friendly_name@x.x.x.x 1 upsmon_remote remote_pass slave




## NUT op Windows (server2012) usb


1. Download de Windows Installer voor Network UPS Tools van http://www.networkupstools.org/download.htm
2. Download "libusb-win32" van http://sourceforge.net/projects/libusb-win32/
3. Voer de installer "NUT-Installer-2.6.5" uit op het doel systeem.
4. Waarschijnlijk zal de volgende melding verschijnen: Try install libusb manually...
5. Nu moet de inf-wizarduits de Library "libusb-win32" uitgevoerd worden – als administrator.
6. Hier moet de USB verbinding van de UPS gekozen worden.
7. Next
8. Nu dient de INF Data in een aparte map opgeslagen worden.
9. In volgende venster moet nu "Install Now" uitgevoerd worden.
10. Open de geschikte map (versie amd64) van de output van de INF data.
11. Kopieer de volgende bestanden uit de output naar de NUT/bin folder:
12. Pas de configuratie bestanden aan.

### Configuratie
1. nut.conf :
        MODE=standalone
2. ups.conf :
[ups]
      driver = usbhid-ups
        port = auto
3. upsd.conf :
        LISTEN 127.0.0.1 3493
        LISTEN 192.168.2.x 3493
4. upsd.users :
        [admin]
            password = simplePassword123
            actions = SET
            instcmds = ALL
            upsmon master

5. upsmon.conf :
        MONITOR ups@localhost 1 admin simplePassword123 master
        POWERDOWNFLAG "C:\killpower"
        SHUTDOWNCMD "C:\\WINDOWS\\system32\\shutdown.exe -s -t 0"

Kopieer libgcc_s_dw2-1.dll van NUT\bin naar NUT\sbin. (Voor Win10 lijken deze 3 .dll niet nodig)
Download van OpenSSL GitHub https://github.com/openssl-net/openssl-net/tree/master/native/windows/x86 libeay32.dll en ssleay32.dll en kopieer in NUT\sbin

Nut start op als service met de pc. De service 'Network UPS Tools' kan herstart worden.

Winnutclient.exe kan de nut-ups uitlezen.


### Troubleshooting (# Windows)
Stop de service en start handmatig in cmd NUT\bin\nut.exe /N op.

LIBEAY32.dll and SSLEAY32.dll are missing; download van github openssl-net of
http://web.archive.org/web/20160826051001/http://indy.fulgan.com/SSL/

I decided on the latest x86 version available there, openssl-1.0.2h-i386-win32.zip. I extracted the two files, LIBEAY32.dll and SSLEAY32.dll, to .\NUT\bin and tried upsd again. 

  C:\Users\Admin>upsd
  Network UPS Tools upsd Windows-v2.6.5-5-7-g72f380c
  listening on 127.0.0.1 port 3493
  Connected to UPS [ups]: usbhid-ups-ups

  C:\Users\Admin>upsmon
  Network UPS Tools upsmon Windows-v2.6.5-5-7-g72f380c
  UPS: ups at localhost (master) (power value 1)
  Using power down flag file C:\killpower

  C:\Users\Admin>upsc ups at localhost
  battery.charge: 100
  battery.charge.low: 10
  battery.charge.warning: 50
  battery.runtime: 3420
  battery.runtime.low: 120
  battery.type: PbAc
  battery.voltage: 27.2
  battery.voltage.nominal: 24.0
  device.mfr: American Power Conversion
  device.model: Smart-UPS C 1000
  device.serial: 3S1520X04472
  device.type: ups
  driver.name: usbhid-ups
  driver.parameter.pollfreq: 30
  driver.parameter.pollinterval: 2
  driver.parameter.port: auto
  driver.parameter.vendorid: 051d
  driver.version: Windows-v2.6.5-5-7-g72f380c
  driver.version.data: APC HID 0.95
  driver.version.internal: 0.38
  ups.beeper.status: disabled
  ups.delay.shutdown: 20
  ups.firmware: UPS 10.0 / ID=1005
  ups.mfr: American Power Conversion
  ups.mfr.date: 2015/05/14
  ups.model: Smart-UPS C 1000
  ups.productid: 0003
  ups.serial: 3S1520X04472
  ups.status: OL
  ups.timer.reboot: -1
  ups.timer.shutdown: -1
  ups.vendorid: 051d

When I run 'upsdrvctl start' I still get the 45-second hang and then only this:

  C:\Users\Admin>upsdrvctl start
  Network UPS Tools - UPS driver controller Windows-v2.6.5-5-7-g72f380c
  Network UPS Tools - Generic HID driver 0.38 (Windows-v2.6.5-5-7-g72f380c)
  USB communication driver 0.32
  interrupt pipe disabled (add 'pollonly' flag to 'ups.conf' to get rid of this message)
  Using subdriver: APC HID 0.95

It doesn't display the UPS model as indicated on p.21 in the PDF documentation:
  e.g. Detected EATON - Ellipse MAX 1100 [ADKK22008]

  PS C:\Users\Admin> Get-Process *ups*

  Handles  NPM(K)    PM(K)      WS(K) VM(M)   CPU(s)     Id ProcessName
  -------  ------    -----      ----- -----   ------     -- -----------
       60       8      908       3896    42     0.00   3280 upsd
       84       9     1344       5328    49     0.09   3348 upsmon
       58       7     1696       4600    47     0.00   4916 usbhid-ups

I know that sounds good, but when I run NUT.exe as a service upsd and upsmon don't start:

  PS C:\Users\Admin> Get-Process *ups*

  Handles  NPM(K)    PM(K)      WS(K) VM(M)   CPU(s)     Id ProcessName
  -------  ------    -----      ----- -----   ------     -- -----------
       58       6     1612       4484    26     0.02   3380 usbhid-ups

Here's the full output of NUT.exe -N:

  C:\Users\Admin>nut -N
  Running in non-service mode

  EventLog : Starting

  EventLog : Starting drivers

  EventLog : Starting upsd

  Network UPS Tools - UPS driver controller Windows-v2.6.5-5-7-g72f380c
  Network UPS Tools upsd Windows-v2.6.5-5-7-g72f380c
  Network UPS lTiosotlesn i-n gG eonne r1i2c7 .H0I.D0 .d1r ipvoerrt  03.43983  (Windows-v2.6.5-5-7-g72f380c)
  USB communication driver 0.32
  interrupt pipe disabled (add 'pollonly' flag to 'ups.conf' to get rid of this message)
  Using subdriver: APC HID 0.95
  EventLog : Starting upsmon

  EventLog : upsd - Startup successful

  Network UPS Tools upsmon Windows-v2.6.5-5-7-g72f380c
  UPS: ups at localhost (master) (power value 1)
  Using power down flag file C:\killpower
  EventLog : upsd - User upsmon at 127.0.0.1 logged into UPS [ups]

However when do I run NUT.exe as intended, as a service, the client/server components don't start. With no indication as to why not.

  C:\Users\Admin>usbhid-ups.exe -a ups -DD

  0.063421  libusb_get_report: libusb0-dll:err [control_msg] sending control message failed, win error: A device attached to the system is not functioning.
  0.063421  Can't retrieve Report 89: Input/output error [A device attached to the system is not functioning. ]
  0.063421  Path: UPS.ff8600fd, Type: Input, ReportID: 0x89, Offset: 0, Size: 8

  0.063421  libusb_get_report: libusb0-dll:err [control_msg] sending control message failed, win error: A device attached to the system is not functioning.
  0.063421  Can't retrieve Report 90: Input/output error [A device attached to the system is not functioning. ]
  0.063421  Path: UPS.ff8600fc, Type: Output, ReportID: 0x90, Offset: 0, Size: 8

It seems that Microsoft Visual C++ 2010 Redistributable Package (x86) is needed (I did not have to install it, so I think it is default on Windows).

## Beeper status and other settings adjustment

upsrw myups@localhost   # Alle values die je kan aanpassen, bijvoorbeeld:
[battery.charge.low]
Remaining battery level when UPS switches to LB (percent)
Type: STRING
Maximum length: 10
Value: 10

upsrw -s ups.beeper.status=1 -u admin -p passwd myups@localhost  # Aanpassen.

upscmd -l myups@localhost   # Alle commando’s, bijvoorbeeld:
beeper.disable - Disable the UPS beeper
beeper.enable - Enable the UPS beeper
test.panel.start - Start testing the UPS panel

upscmd -u admin -p passwd myups@localhost test.battery.start.quick
# Initieer een snelle batterij test.




## Home Assistant .yaml configuratie voor NUT


### ###### Configuration ########
shell_command:
  beeper_disable: upscmd -u admin -p pass smartups@192.168.i.p beeper.disable
  beeper_enable: upscmd -u admin -p pass smartups@192.168.i.p beeper.enable
  initiate_selftest_quick: upscmd -u admin -p pass smartups@192.168.i.p test.battery.start.quick
  initiate_selftest_deep: upscmd -u admin -p pass smartups@192.168.i.p test.battery.start.deep
  initiate_selftest_stop: upscmd -u admin -p pass smartups@192.168.i.p test.battery.stop
  initiate_paneltest_start: upscmd -u admin -p pass smartups@192.168.i.p test.panel.start
  initiate_paneltest_stop: upscmd -u admin -p pass smartups@192.168.i.p test.panel.stop
### ###### Sensor #########
- platform: nut
  name: smartups
  host: 192.168.i.p
  port: 3493
  alias: smartups
  username: admin
  password: pass
  resources:
    - ups.status
    - battery.charge
    - battery.runtime
    - battery.voltage
    - ups.mfr
    - ups.model
    - ups.serial
    - input.voltage
    - ups.beeper.status
    - ups.test.result
    - battery.temperature
### ###### Scripts #########
  beeper_enable:
    alias: "shell_command.beeper_enable"
    sequence:
      - service: shell_command.beeper_enable
  beeper_disable:
    alias: "shell_command.beeper_disable"
    sequence:
      - service: shell_command.beeper_disable
  initiate_selftest_quick:
    alias: "shell_command.initiate_selftest_quick"
    sequence:
      - service: shell_command.initiate_selftest_quick
  initiate_selftest_deep:
    alias: "shell_command.initiate_selftest_deep"
    sequence:
      - service: shell_command.initiate_selftest_deep
  initiate_selftest_stop:
    alias: "shell_command.initiate_selftest_stop"
    sequence:
      - service: shell_command.initiate_selftest_stop
  initiate_paneltest_start:
    alias: "shell_command.initiate_paneltest_start"
    sequence:
      - service: shell_command.initiate_paneltest_start
  initiate_paneltest_stop:
    alias: "shell_command.initiate_paneltest_stop"
    sequence:
      - service: shell_command.initiate_paneltest_stop
### ###### Groups ########
UPS:
  name: UPS
  icon: mdi:battery
  view: true
  entities:
#  - group.UPS1
  - group.UPS2

UPS2:
  name: SmartUPS3000
  view: false
  entities:
  - sensor.smartups_status_data
  - sensor.smartups_battery_runtime
  - sensor.smartups_battery_charge
  - sensor.smartups_battery_voltage
  - sensor.smartups_input_voltage
  - sensor.smartups_battery_temperature
  - sensor.smartups_beeper_status
  - script.beeper_disable
  - script.beeper_enable
  - sensor.smartups_manufacturer
  - sensor.smartups_model
  - sensor.smartups_serial_number
  - sensor.smartups_selftest_result
  - script.initiate_selftest_quick
  - script.initiate_selftest_deep
  - script.initiate_selftest_stop
  - script.initiate_paneltest_start
  - script.initiate_paneltest_stop
### ###### Customize ########
  sensor.smartups_status_data:
    friendly_name: 'UPS Status'
    icon: mdi:battery-unknown
  sensor.smartups_battery_voltage:
    friendly_name: 'Batterij Voltage'
    icon: mdi:car-battery
  sensor.smartups_beeper_status:
    friendly_name: 'Beeper Status'
    icon: mdi:volume-low
  sensor.smartups_battery_runtime:
    friendly_name: 'Batterij Doorlooptijd'
    icon: mdi:timer
  sensor.smartups_manufacturer:
    friendly_name: 'Producent'
    icon: mdi:information-outline
  sensor.smartups_model:
    friendly_name: 'Model'
    icon: mdi:information-outline
  sensor.smartups_serial_number:
    friendly_name: 'Serienummer'
    icon: mdi:information-outline
  sensor.smartups_battery_charge:
    friendly_name: 'Batterij Lading'
    icon: mdi:battery-charging
  sensor.smartups_input_voltage:
    friendly_name: 'Ingang Voltage'
    icon: mdi:power-plug
  sensor.smartups_selftest_result:
    friendly_name: 'Zelf Test'
    icon: mdi:checkbox-marked
  sensor.smartups_battery_temperature:
    friendly_name: 'Inverter Temperatuur'
    icon: mdi:thermometer
  script.beeper_disable:
    friendly_name: 'Beeper Uitschakelen'
    icon: mdi:volume-mute
  script.beeper_enable:
    friendly_name: 'Beeper Inschakelen'
    icon: mdi:volume-high
  script.initiate_selftest_quick:
    friendly_name: 'Start Snelle Batterij Test'
    icon: mdi:play
  script.initiate_selftest_deep:
    friendly_name: 'Start Diepe Batterij Test'
    icon: mdi:skip-forward
  script.initiate_selftest_stop:
    friendly_name: 'Stop Batterij Test'
    icon: mdi:stop
  script.initiate_paneltest_start:
    friendly_name: 'Start Paneel Test'
    icon: mdi:play
  script.initiate_paneltest_stop:
    friendly_name: 'Stop Paneel Test'
    icon: mdi:stop




## Complete NUT configuratie files


### ###### nut.conf #######
MODE=standalone
### ###### ups.conf #######
[smartups]
        driver = usbhid-ups
        port = auto
        desc = "APC SmartUPS"
### ###### upsd.conf #######
# =======================================================================
# STATEPATH <path>
# STATEPATH /var/run/nut
# =======================================================================
# LISTEN <address> [<port>]
LISTEN 127.0.0.1 3493
# LISTEN ::1 3493
LISTEN 192.168.i.p 3493
# =======================================================================
# MAXCONN <connections> # do not set
# MAXCONN 1024
# This defaults to maximum number allowed on your system.
# =======================================================================
# CERTFILE <certificate file>
# CERTFILE /usr/local/ups/etc/upsd.pem
# =======================================================================
# CERTPATH <certificate file or directory>
# CERTPATH /usr/local/ups/etc/cert/upsd
# =======================================================================
# CERTIDENT <certificate name> <database password>
# CERTIDENT "my nut server" "MyPasSw0rD"
# =======================================================================
# CERTREQUEST <certificate request level>
# CERTREQUEST REQUIRE
### ###### upsd.users #######
[admin]
        password = pass
        actions = set
        actions = fsd
        instcmds = all
#[pfy]
#        password = duh
#        instcmds = test.panel.start
#        instcmds = test.panel.stop
[monmaster]
        password = pass
        upsmon master
[monslave]
        password = pass
        upsmon slave
### ###### upsmon.conf ######
# --------------------------------------------------------------------------
# RUN_AS_USER <userid>
# RUN_AS_USER nobody
# --------------------------------------------------------------------------
# MONITOR <system> <powervalue> <username> <password> ("master"|"slave")
MONITOR smartups@192.168.i.p 1 monmaster pass master
# --------------------------------------------------------------------------
# MINSUPPLIES <num>
MINSUPPLIES 1
# --------------------------------------------------------------------------
# SHUTDOWNCMD "<command>"
SHUTDOWNCMD "C:\\WINDOWS\\system32\\shutdown.exe -s -t 0"
# --------------------------------------------------------------------------
# NOTIFYCMD <command>
# NOTIFYCMD /usr/local/ups/bin/notifyme
# --------------------------------------------------------------------------
# POLLFREQ <n> 
# Polling frequency for normal activities, measured in seconds.
POLLFREQ 5
# --------------------------------------------------------------------------
# POLLFREQALERT <n>
# Polling frequency in seconds while UPS on battery.
POLLFREQALERT 5
# --------------------------------------------------------------------------
# HOSTSYNC - How long upsmon will wait before giving up on another upsmon
HOSTSYNC 15
# --------------------------------------------------------------------------
DEADTIME 15
# --------------------------------------------------------------------------
POWERDOWNFLAG C:\Killpower
# --------------------------------------------------------------------------
# NOTIFYMSG <notify type> "message"
# NOTIFYMSG ONLINE	"UPS %s on line power"
# NOTIFYMSG ONBATT	"UPS %s on battery"
# NOTIFYMSG LOWBATT	"UPS %s battery is low"
# NOTIFYMSG FSD		"UPS %s: forced shutdown in progress"
# NOTIFYMSG COMMOK	"Communications with UPS %s established"
# NOTIFYMSG COMMBAD	"Communications with UPS %s lost"
# NOTIFYMSG SHUTDOWN	"Auto logout and shutdown proceeding"
# NOTIFYMSG REPLBATT	"UPS %s battery needs to be replaced"
# NOTIFYMSG NOCOMM	"UPS %s is unavailable"
# NOTIFYMSG NOPARENT	"upsmon parent process died - shutdown impossible"
#
# Note that %s is replaced with the identifier of the UPS in question.
#
# Possible values for <notify type>:
# ONLINE   : UPS is back online
# ONBATT   : UPS is on battery
# LOWBATT  : UPS has a low battery (if also on battery, it's "critical")
# FSD      : UPS is being shutdown by the master (FSD = "Forced Shutdown")
# COMMOK   : Communications established with the UPS
# COMMBAD  : Communications lost to the UPS
# SHUTDOWN : The system is being shutdown
# REPLBATT : The UPS battery is bad and needs to be replaced
# NOCOMM   : A UPS is unavailable (can't be contacted for monitoring)
# NOPARENT : The process that shuts down the system has died (shutdown impossible)
# --------------------------------------------------------------------------
# NOTIFYFLAG ONLINE	SYSLOG+WALL
# NOTIFYFLAG ONBATT	SYSLOG+WALL
# NOTIFYFLAG LOWBATT	SYSLOG+WALL
# NOTIFYFLAG FSD	SYSLOG+WALL
# NOTIFYFLAG COMMOK	SYSLOG+WALL
# NOTIFYFLAG COMMBAD	SYSLOG+WALL
# NOTIFYFLAG SHUTDOWN	SYSLOG+WALL
# NOTIFYFLAG REPLBATT	SYSLOG+WALL
# NOTIFYFLAG NOCOMM	SYSLOG+WALL
# NOTIFYFLAG NOPARENT	SYSLOG+WALL
#
# Possible values for the flags:
# SYSLOG - Write the message in the syslog 
# WALL   - Write the message to all users on the system
# EXEC   - Execute NOTIFYCMD (see above) with the message
# IGNORE - Don't do anything
# If you use IGNORE, don't use any other flags on the same line.
# --------------------------------------------------------------------------
RBWARNTIME 43200
# --------------------------------------------------------------------------
NOCOMMWARNTIME 300
# --------------------------------------------------------------------------
FINALDELAY 5
# --------------------------------------------------------------------------
# CERTPATH /usr/local/ups/etc/cert/upsmon
# CERTPATH /usr/ssl/certs
# -----------------------
# CERTIDENT "my nut monitor" "MyPasSw0rD"
# --------------------------------------------------------------------------
# CERTHOST localhost "My nut server" 1 1
# --------------------------------------------------------------------------
# CERTVERIFY - make upsmon verify all connections with certificates
# CERTVERIFY 1
# --------------------------------------------------------------------------
# FORCESSL - force upsmon to use SSL
# FORCESSL 1