### Default SSH username and password

Username: pi

Password: hestia

SSH port: 22

### Switch between °C and °F



SSH into your HestiaPi Touch (credentials: pi/hestia)

Navigate to scripts dir:

`cd /home/pi/scripts`

and run:

`sudo ./C2F.sh`

or to go back to Celsius:

`sudo ./F2C.sh`

Enter hestia at the password prompt. Within seconds the temperature displayed on the left of the LCD will change to F values and after a few seconds (once the rules file gets processed) the setpoint value on the right will update too.

### MQTT configuration

Confirm by subscribing from another laptop to all (#) MQTT IDs and listen for published messages while you play with your HestiaPi. For Linux users, run this in a terminal:

`mosquitto_sub -h [HESTIA_PI_IP] -d -t hestia/#`

### How to shutdown HestiaPi
SSH into and run

`sudo shutdown -h now`

Your SSH session will close. If you watch the Touch LCD it will display the termination messages of all the parts of the OS and then it will turn white. You can now remove power.

Note: This is the ideal way to turn your HestiaPi Touch off to avoid SD card corruption. Under normal circumstances we haven’t seen SD card corruption happening if you simply remove power as most operations are tweaked to happen in memory (tmpfs) and not inside your SD.