Given below are the steps to assemble and wire this circuit:

# Flex Sensor Assembly

* **SOLDER THE FLEX SENSOR**    

   Solder jumper wires to the flex sensor to make connections to the breadboard easier.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%201%20Flex%20Sensor%20Soldering.png)   

                                                                                                                                                
* **ATTACH THE FLEX SENSOR**

   Attach the other ends of the jumper wires to the breadboard.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%202%20Attaching%20the%20Flex%20Sensor.png)


* **ATTACH THE RESISTOR**

   Since the Flex sensor is a variable resistor, it does not matter which side is connected to the resistor. In this project, I have connected the thick strip to the resistor. 

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%203%20Attaching%20the%20resistor.png)


# DRV2605 Motor Driver Assembly


* **PREPARE THE HEADER STRIP**

   Cut the header strip to the length required and insert it into the breadboard with the long pins down.  

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%204%20Attaching%20the%20header%20strip.png)


* **PLACE THE BREAKOUT BOARD**

   Place the DRV 2605 over the header strip so that the short pins poke through the holes.  

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%205%20Attaching%20the%20driver.png)


* **SOLDER THE MOTOR DRIVER**

   Solder all the pins for more reliable contact. Be sure to solder the longer Power/Data pin first.  

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%206%20Soldering%20the%20driver.png)


* **ATTACH THE MOTOR**

   Attach the motor directly into the Motor+ and Motor- pads. To do this, slip the wires into the holes in the middle of the pads.  

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%207%20Attaching%20the%20motor.png)


* **SOLDER THE MOTOR**

   Solder the wires in place.  

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%208%20Soldering%20the%20motor.png)


# Wiring

* Connect the 5V pin in the Arduino to one end of the breadboard to create a common 5V source.

* Connect a GND pin in the Arduino next to the 5V to create a common GND.

* Connect the thin side of the flex sensor to GND.

* Connect the thick side of the flex sensor (the one that is already connected to the resistor) to Analog pin A0.

* Connect the other end of the resistor to 5V.

* Connect Vin in the DRV2605 to 5V.

* Connect GND in the DRV2605 to the common GND.

* Connect the SCL pin in the DRV2605 to Analog pin A5.

* Connect the SDA pin in the DRV2605 to Analog pin A4.

# YOU’RE DONE!

Here is a fritzing schematic of the circuit. The DRV2605 is shown as an IC.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2019%20Fritzing%20Schematic.png)

Finally, check that all the connections are secure before moving on.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%209%20Final%20circuit%201.png) ![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2010%20Final%20ciruit%202.png) ![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2011%20Final%20circuit%203.png)

### [NEXT: CODE AND DOWNLOADS](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/CODE-AND-DOWNLOADS)

### [PREVIOUS: MATERIALS AND DESCRIPTION](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/MATERIALS-AND-DESCRIPTION)   