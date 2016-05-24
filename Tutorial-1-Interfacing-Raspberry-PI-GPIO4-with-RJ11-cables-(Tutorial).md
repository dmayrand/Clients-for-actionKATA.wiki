The idea of Interfacing GPIO to RJ11 cables is to make it easy to swap/add peripherals without the need to directly access the RPI.

In this tutorial we will create a digital 3 way wires cable to work with the Digital DS18B20 Thermometer.

What you'll need:
- RJ11 Cable (Minimum 4 Wires)<br>
 <img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gSUszQzRuUWhkaUU" width="200px"  />
- 3 Female Connectors for RPI GPIO. Preferably with matching RJ11 colors.<br>
<img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gU3FKSjZGc1FNZ28" width="200px"  />
- A Female to Female RJ11 connector (Minimum of 4 wires)<br>
<img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gbTZOMEU2RjZyek0" width="200px"  />
<img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gU0gyVUJReGdiWDQ" width="200px" height="200px" />

- A 4.7K resistor
- Some electrical wire isolator (Heat Shrink or Electrical tape)

Step by Step Instructions
1. Cut the RJ11 cable to your required length.
2. Strip the RJ11 wires and discard the Black One.<br>
<img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gcUhmQzI0OEF6Q0E" width="200px"  />
<br>3. Strip the Red, Yellow and Green wires of the RJ11 and the Female GPIO wires.
<br>4. Connect the Wires and the 4.7K. Resistor as showed <br>
<img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gbUlOdWhxVEdEdEk" width="200px"  />
<br>5. Solder and Isolate the wires with preferably heat shrink. (You can use electrical tape but heatshrink does a better job). <br>
<img src="https://drive.google.com/uc?export=download&id=0B3bgtgHDEf5gUUk1T2EweHRSZ2s" width="200px"  />
<br>Finally connect the Female wire to the Raspberry PI. 
Red to 3.3+
Green to ground
Yellow to GPIO4

