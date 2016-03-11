# Materials

Here is everything we need for this project:

1. Flex Sensor  
2. 10K Resistor  
3. DRV2605 Motor Driver  
4. Vibration Motor  
5. Arduino Uno  
6. Breadboard 
7. Wires

# Description

And here is an overview of the different components of the project:  

**Input:** Flex Sensor  
**Output:** Vibration Motor  
**Chip:** DRV2605L Haptic Motor Controller  
**Micro-controller:** Arduino Uno 

## Flex Sensor

A flex sensor uses carbon on a strip of plastic to act like a variable resistor. The resistance changes by flexing the component. The sensor bends in one direction, the more it bends, the higher the resistance gets. For this project, I am bending it in both directions, and have assigned different outputs for each direction.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2017%20Flex%20Sensor.png)

## Vibration Motor

This tiny motor is perfect for near-silent, but most importantly, haptic indicators. With a 2-3.6V operating range, these units shake crazily at 3V. Once anchored to a PCB or within a pocket, the unit vibrates softly but noticeably. This high quality unit comes with a 3M adhesive backing and reinforced connection wires. This unit is perfect for our purposes with the gloves. The feedback is not too sudden, loud, or excessive. It vibrates softly, but noticeably, and can give appropriate feedback from our mouse.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2015%20Vibration%20Motor.png)

## DRV2605 Haptic Motor Driver

The DRV2605L is a motor driver specifically designed to control haptic motors, such as vibration motors. This driver has the ability to have various effects when driving a vibrator motor. For example, ramping the vibration level up and down, 'click' effects, different buzzer levels, or even having the vibration follow a musical/audio input.  

This chip is controlled over I2C - after initialization, a 'string' of multiple effects can be strung together in the chips memory and then triggered to actuate in a row. The built in effects are much much nicer than just 'on' and 'off' and will make your haptic project way nicer feeling. There are a total of **117 effects** you can pick from, and you can 'string' up to **7** of them in a row!

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2013%20DRV2605%202.png) | ![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2014%20DRV%202605%203.png)
|---|---|
 
**Power Pins**

The motor driver/controller on the breakout requires 3-5V power. You can use either, whichever logic level you use on your embedded processor.

Vin - To power the board, give it the same power as the logic level of your microcontroller - e.g. for a 5V micro like Arduino, use 5V  

GND - common ground for power and logic

**I2C Pins**  

SCL - I2C clock pin, connect to your microcontrollers I2C clock line. This pin can be used with 3V or 5V logic, and there's a 10K pullup on this pin.  

SDA - I2C data pin, connect to your microcontrollers I2C data line. This pin can be used with 3V or 5V logic, and there's a 10K pullup on this pin.  

**Other!** 
 
IN/TRIG - This is a general purpose pin that can be used for a couple different uses. One use is to read analog audio in to control the audio-to-haptic code. Another use is to 'trigger' the effects to go rather than sending a I2C command.
  
## Arduino Uno

The Uno is a microcontroller board based on the ATmega328P. It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2016%20Arduino%20Uno.png)

### [NEXT: ASSEMBLY AND WIRING](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/ASSEMBLY-AND-WIRING)

### [PREVIOUS: HOME](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki)  
