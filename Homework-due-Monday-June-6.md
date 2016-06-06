# Homework due Monday June 6

**◾what happen to my robot?**

I Added the light sensors and then Program it to my robot to seek light. with this coding   
  

***
/*
   Two light sensors added to the H-bridge to make a light seeking robot
 
   This program corresponds to the schematics here:
   Arduino Tutorial: How to use an H-Bridge with Arduino to control a permanent magnet DC motor
   and here:
   Arduino Tutorial: How to use an H-Bridge with Arduino to control a permanent magnet DC motor
*/
 
// The "const" keyword prevents these variables from changing
// Control pins for the left half of the H-bridge
// I would add the word "left" or "right to the variable
// names but I want to use exactly the same names that are on
// the schematics
const int enable1 = 6; // PWM pin for speed control
const int in1 = 4;
const int in2 = 2;
// Control pins for the right half of the H-bridge
const int enable2 = 9; // PWM pin for speed control
const int in3 = 8;
const int in4 = 7;
 
// light sensors
const int leftLDR = A0;
const int rightLDR = A1;
 
void setup () {
  pinMode( enable1, OUTPUT);
  pinMode( in1, OUTPUT);
  pinMode( in2, OUTPUT);
 
  pinMode( enable2, OUTPUT);
  pinMode( in3, OUTPUT);
  pinMode( in4, OUTPUT);
  Serial.begin(9600);
  analogWrite (enable1, 200);
  analogWrite (enable2, 200);
}
 
void loop () {
 
  if (analogRead (leftLDR) > analogRead (rightLDR) ) {
    // Left motor reverse
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
 
    // Right motor forward
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);
  } else {
    // Left motor forward
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
 
    // Right motor reverse
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);
  }
} 
***
         

In the lap when I test the sensor it start slow then when I put my hand it become faster, but when I went back home my robot first didn't want to work then I notice some wiring problem I think because when I moved it.
So when I did it again at home What I think that's going to happen is that both left and right sensor would work to let the motor speed slow, but what really happened was the left sensor was the one that mostly control it, I didn't notice any thing from the right sensor. however the left sensor was controlling the left motor to slow down more than the right motor, I think it might be the coding that let it behave different.
but what's really confusing me is that when me and my sister did the same steps and her results was different than me. so, the fact here is that the sensor can control. 
     
**Here is the two links of my video to show what I'm talking about:**  

* http://alaafelemban.tumblr.com/post/145494296928/robot-responding-to-light

* http://alaafelemban.tumblr.com/post/145517251297/robot-light-responding

**◾My Test of Ultrasonic Distance Measuring Sensor.**

I put the VCC to Arduino 5v
 GND to Arduino GND
 Echo to Arduino pin 11
 Trig to Arduino pin 12 
then uplode the coding to Arduino. File > examples > basics > AnalogReadSerial > Serial Monitor
number shown was in cm it start out from 3,4 and when I put my hand near it start 2cm and when I go back slowly it givs me 5,6,16,22 the largest number it shows me 27cm

**◾Readings**    

**Sensors A guide to the proper use and appreciation of sensors**    

1- Each sensors have their own methods of interfacing, Some need pull-up resistors, some need certain power supplies, some use lots of power, some don't.    
2-sensors type that are most common:   
 
◾Force sensitive resistor - Used to detect physical pressure such as pinching, squeezing, pushing, brushing
◾Photocells - Used to detect light/dark, breakbeams, simple object detection
◾Temperature - Used to determine environmental temperature
◾Tilt sensors - Used to detect motion/vibration and orientation.
◾PIR sensors - Used to detect motion activity such as animals or people
◾Thermocouple - Used for temperature measurements, usually those above 150°C
◾IR receivers - Used to detect IR signals from remote controls    

3- how IR receivers sensors works? 

**◾The two sensors that I think it's very interesting and would like to learn more about them**    
* Adafruit 9-DOF Absolute Orientation IMU Fusion Breakout - BNO055
* MCP9808 High Accuracy I2C Temperature Sensor Breakout Board   
I chooses this two because the first one remind me of the 3d scanner and I was really amazed when I first saw it. the second one I choose it because iphones always give us warning when its too hot so I was like how did it know that! 


**◾Read this function tutorial for Arduino**     

◾Two things I have learned   
1- we have function because it is a way for programmers to reuse code without having to rewrite the code. and it also time saving.    
2-when we select function name we should be clear and short   
  
◾Questions and confusing I have after reading   
1- What is parameter?    
2-An argument consists of both a datatype and a name. For instance, one could specify a function that adds two integers like this: int add( int x, int y){ return x+y; }.

**◾The Adafruit stepper motor tutorial**     

◾Two things I have learned   
1- Stepper motors can move accurately.   
2-The motor has a 5-way socket on the end, 4 of them will be used and will be connected to the H bridge.
3- we will use 12, 11, 10 ,9 pins in arduino   
  
◾Questions and confusing I have after reading   
1- What is coil?    
2-coding order and tell the motor how many steps I need is confusing.

**◾the Adafruit servo motor tutorial**   

◾Two things I have learned
1- The servo motor has three leads.  
2- adding a high value capacitor (470uF or greater) between GND and 5V on the breadboard, to avoid damage Arduino   

◾Questions and confusing I have after reading   
1- What 100 µF capacitor do?   
2-why do we need the Knob?  


***




