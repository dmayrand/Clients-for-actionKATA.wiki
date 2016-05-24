If you want to extend your cable, the Rj11 cable must not be twisted.
All examples uses 4 Wires RJ11.
 
Digital Thermometer 3 wires (DS18B20). (https://www.adafruit.com/product/381)
Red connects to 3-5V, Blue/Black connects to ground and Yellow/White is data.

Note that GPIO 4 on the RaspberryPI must use for the this Thermometer to work.
Also you must enable dtoverlay for that GPIO.

On Raspberry PI do the following:<br>
**sudo nano /boot/config.txt**<br>
Add the following line at the end of the file<br>
**dtoverlay=w1-gpio,gpiopin=4**<br>
Then reboot the device:<br>
**sudo reboot**<br>


RJ11 wires connected to Thermometer
