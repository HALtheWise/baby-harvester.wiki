Setting up the Baby Harvester software on a Raspberry Pi 3 is mostly painless!

## Setup

### OS
Start with a fresh raspbian image (Not lite, we’ll need the GUI). Instructions on imaging found [here](https://www.raspberrypi.org/documentation/installation/installing-images/).

Set up [ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/).

Clone the baby harvester repository to the home directory of the pi:
```
$ git clone https://github.com/HALtheWise/baby-harvester
```

### Chromedriver
We’ll also need to install and configure chromedriver. The latest package for ARM is found [here](https://packages.debian.org/stretch/armhf/chromium-driver/download). You can either install the deb, and add `/usr/lib/chromium-browser/chromedriver` to your PATH, or unzip it and manually move it to `/usr/local/bin`. Be sure to make it executable.


### Dependencies
Pipenv is a little buggy on raspberry pi’s. In this case, we can just use the system python. Install dependencies like so:

```
$ sudo apt install python3-gpiozero python3-requests python3-paho-mqtt python3-selenium python3-adafruit-thermal 
```
### Disable screensaver

Disable the Raspbian screensaver like [this](https://www.raspberrypi.org/forums/viewtopic.php?t=57552). E.G. add the following lines to `/etc/xdg/lxsession/LXDE-pi/autostart`:
```shell
@xset s noblank 
@xset s off 
@xset -dpms
```
Or by simply running `xscreensaver` and disabling it in the GUI

### Autostart
And set the script to run when the DE starts by appending the following to `/home/pi/.config/lxsession/LXDE-pi/autostart`:
```
@source /home/pi/baby-harvester/env.local
@python3 /home/pi/baby-harvester/test.py
```


And you should be all set!

### Unit file
For fast testing, there's also a systemd unit file. This allows you to bring the service up and down without powercycling the pi.

Comment out the lines in LXDE autostart, and do the following:
```
$ sudo cp ./babyHarvest.service /lib/systemd/system/
$ sudo systectl daemon-reload
```
You may then start or stop the service via systemctl, e.g.
```
$ sudo systemctl start babyHarvest.service
```