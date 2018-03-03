1 - PIP3<br>
sudo apt-get install python3-pip

1- GPIO<br>
sudo apt-get install python-rpi.gpio python3-rpi.gpio

2 - PIFACE (install only if hardware is present)<br>
sudo pip3 install pifacecommon<br>
sudo pip3 install pifacedigitalio


3- To enable digital thermometer protocol
sudo nano /boot/config.txt
then add at the bottom:
dtoverlay=w1-gpio,gpiopin=4



