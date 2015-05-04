The HAMShield library has many powerful functions to get you started. 

#### Getting Started

To get started, you will need to include the libraries and create a radio. You can call it what you wish. In our examples, we call it just 'radio'.

    /* My Awesome New HAM Radio Idea */

    #include <HAMShield.h>
    #include <Wire.h>
    
    HAMShield radio;

In the above example, we include the HAMShield and Wire libraries. These are critical libraries that are used to control the radio as well as communicate with the radio. The second function creates an object of the HAMShield type. You do not need to know what this means - just make sure its always written in your sketch outside of the setup() and loop() functions.



