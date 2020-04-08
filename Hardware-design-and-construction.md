In this section, we will give you a tutorial how to make a simple stackable module, as well as the connection between the modules.  Wiring and connection inside the modules are totally depends on each module which is not included in this document.

![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/stackable-proto-2.png?raw=true)

# Features
- Stackable modules with up to 9 pins connection between modules.
- Provides quick and easy way to make a prototype of the stackable modules.
- Rather using 3D printing, using off-the-shelves parts are faster to make and more durable.

# Parts for making one module
- 7x9x5cm [plastic stackable box, NAM NGAI HONG brand](https://www.homepro.co.th/p/1007656).      1pcs
- DB-9 Male connector		1pcs
- DB-9 Female connector *Main unit doesn’t required this part  1pcs
- M3 Nut			Sensors module: 4pcs / Main module: 2pcs 
- M3 8mm Bolt			Sensors module: 4pcs / Main module: 2pcs

# Tools
-	Scroll Saw - เลื่อยฉลุ
-	Electric drill with 2.5 mm and 3.5 mm Drill bit
-	File

# Step-by-step making guide
1. Print the cutting [template](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/template/DB9headerCutout.pdf)
2. Cut the paper along the black dashes line and stick to the outside of the box
The top plate is on the lid, receive the connection from previous module, main module doesn’t require to cut the top plate.
![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/instruction-2.png?raw=true)

The bottom plate is on the bottom of the box, send the connection to next module.
 
3. Cut the plastic box along the black solid line

![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/instruction-3-1.png?raw=true)

![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/instruction-3-2.png?raw=true)

Tips: To avoid crack, you might want to drill small holes using 2.5mm bit before going with larger 3.5 mm bit.
Adding oil to the saw blade helps cutting easier.

4.	File and sanding 
5.	Add the DB-9 Connector

![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/instruction-5-1.png?raw=true)

For the top piece, DB-9 Connector plate must be outside of the box.

![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/instruction-5-2.png?raw=true)

For the bottom piece, DB-9 connector plate must be inside of the box
 
6.	Add nuts and bolts to mount the DB-9 Connector


# DB-9 Pinout
The modules must directly connect the lines from receiving side to sending side according to this format. The microprocessor inside the module connected in parallel to those lines.

![](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Wiki/images/db-9-over-i2c.png?raw=true)

* Pin 1: 5v
* Pin 2: 3.3v
* Pin 3: GND
* Pin 4: SCL (5v logic level)
* Pin 5: SDA (5v logic level)

 



