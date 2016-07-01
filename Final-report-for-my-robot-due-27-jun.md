Final report for my robot
![](http://alaafelemban.tumblr.com/post/146764834634?utm_campaign=SharedPost&utm_medium=Email&utm_source=TumblriOS)
***
# My plan

the plan is to let the robot
 - blink
 -let him go forward
 - then measure Distance
 - if it's < 15 it will go back word
 - then check the light sensor 
 - if (analogRead (leftLDR) > analogRead (rightLDR)
  - it will turn Left, and turn right if other
- Sweep and measure
 - fade

## Problems I faced  
  
- The motor wasn't working
- The steps inside loop should go in order but the motor and servo was working together
- The light sensor didn't work well it did something not supposed to do like slow down the speed of the motor   
- The If statement in my code didn't want to work
- short weirs
- turn left keep the robot spinning

### How did I solve the problems?  

when I face problem I see where is it and try everything I know try to find solution and ask people..  
- The motor didn't work because in my code I wrote goForward; Delay(5000); to solve the problem I found that I should write goForward(5000);
- Make sure to put a clear order and one by one in the coding
- The light sensor didn't work because the resistor was the wrong type so I change it.
- I missed the curly Brackets in my if statement that's  why it didn't work

### Things I learned and to to keep in mind to avoid problems:  
  
- make sure to not forget and of ; () {}   
- batteries   
- resistors type
- pin numbers 
- the short strict  
- Serial.println Helps following the robot 

**here is my code:**   

https://github.com/CCA-Robotics-Summer-2016/alaa_felemban/blob/master/final%20project
     

