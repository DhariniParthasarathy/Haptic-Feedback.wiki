# Code

There are a few specific commands you need to use this particular chip. First, you would have to include the libraries used:

    #include <Wire.h>
    #include "Adafruit_DRV2605.h"

In setup, you should include the following:

    drv.begin();
    drv.selectLibrary(1);
    drv.setMode(DRV2605_MODE_INTTRIG);

The main command in the library is the following. This is to set the effects in a particular waveform.

    drv.setWaveform('Effect #', Effect);

Here 'Effect #' tells you where in the string you are, whether it is the first effect in the string, or the seventh. The 'Effect' tells you which of the 117 effects you are using. 

To string multiple effects together, you would do the following:

    drv.setWaveform(0, 1);                  //Play Effect 1 first           
    drv.setWaveform(1, 2);                  //Play Effect 2 next
    drv.setWaveform(2, 3);                  //Play Effect 3 Next

To end the effect, here is what you would do:

    drv.setWaveform(4, 0);                  //End waveform

For the effect to play, you will also need to give the drv.go(); command after assigning the effects.

### Given below is the code used for this project:

    #include <Wire.h>
    #include "Adafruit_DRV2605.h"

    Adafruit_DRV2605 drv;

    //Constants:
    const int flexPin = A0;                 //pin A0 to read analog input

    //Variables:
    int value; //save analog value


    void setup()
    {
  
      Serial.begin(9600);                   //Begin serial communication
  
      drv.begin();
      drv.selectLibrary(1);
      drv.setMode(DRV2605_MODE_INTTRIG);

    }

    void loop()
    {
  
      value = analogRead(flexPin);          //Read and save analog value from potentiometer
      Serial.println(value);                //Print value

      if (value > 650)
      {
        // set the effect to play
        drv.setWaveform(0, 84);             // play effect 84 
        drv.setWaveform(1, 1);              // play effect 1
        drv.setWaveform(2,0);               // end waveform  

        drv.go();
        delay(500);
      }

      else if (value < 500)
      {
        drv.setWaveform(0, 1);              // play effect

        drv.go();
      }

      else 
      {
        drv.setWaveform(0, 0);              // end all waveforms

        drv.go();
      }
    }

Here is a link to the code as well:

<a href="https://github.com/DhariniParthasarathy/Haptic-Feedback/blob/master/Code%20Base/CODE.ino" target="_blank">CODE HERE</a>

Also, the Code Base for this project is given below. Here, the first file, 'Code' is the code I used for my project, and the other two files starting with 'CodeBase' are the code bases that I used for my code.

<a href="https://github.com/DhariniParthasarathy/Haptic-Feedback/tree/master/Code%20Base" target="_blank">CODE BASE</a>

# Downloads

You will need to download the Adafruit DRV2605 Library for this project to work. Given below is the link to do so directly:

[Adafruit DRV2605 Library](https://github.com/adafruit/Adafruit_DRV2605_Library/archive/master.zip)

You can also visit the GitHub repository given **<a href="https://github.com/adafruit/Adafruit_DRV2605_Library" target="_blank">here</a>** to download from there.

After it is downloaded, rename the uncompressed folder Adafruit_DRV2605 and check that the Adafruit_DRV2605 folder contains Adafruit_DRV2605.cpp and Adafruit_DRV2605.h

Place the Adafruit_DRV2605 library folder in your arduinosketchfolder/libraries/ folder. 
You may need to create the libraries subfolder if its your first library. Restart the IDE.

# Datasheets

Given below is link to data sheets for the flex sensors and the DRV2605 Motor Driver:

[DRV2605 Data Sheet](https://www.adafruit.com/datasheets/DRV2605.pdf)

[Flex Sensor Data Sheet](https://www.sparkfun.com/datasheets/Sensors/Flex/flex22.pdf)

Please refer to these data sheets for further applications.

### [NEXT: VIDEO](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/VIDEO)

### [PREVIOUS: ASSEMBLY AND WIRING](https://github.com/DhariniParthasarathy/Haptic-Feedback/wiki/ASSEMBLY-AND-WIRING)