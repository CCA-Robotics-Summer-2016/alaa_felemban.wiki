# Homework due Monday June 13

/*
   I am Alaa felemban this is a program for my robot that uses both the light sensors and the distance measuring sensor:
 
1.Measure distance  

2.If the distance measurement is invalid, do nothing  

3.If the distance is more than 50 cm, check the light sensors  

A.If there is more light to the left, go left for a short while  

B.If there is more light to the right, go right for a short while  

4.If the distance is less than 50 cm, go backwards (reverse) for a short while  

*/  

// Control pins for the right half of the H-bridge

const int enable2 = 9; // PWM pin for speed control

const int in3 = 8;

const int in4 = 7;

//other half

const int enable1 = 6; // PWM pin for speed control

const int in1 = 4;

const int in2 = 2;

// ultrasonic distance measuring sensor

const int trigPin = 12;

const int echoPin = 11;

// light sensor

const int leftLDR = A0;

const int rightLDR = A2;

void setup() {

  Serial.begin (9600);

  // pins for the ultrasonic distance measuring sensor

  pinMode(trigPin, OUTPUT);

  pinMode(echoPin, INPUT);

  // motors

  pinMode( enable1, OUTPUT);

  pinMode( in1, OUTPUT);

  pinMode( in2, OUTPUT);

  pinMode( enable2, OUTPUT);

  pinMode( in3, OUTPUT);

  pinMode( in4, OUTPUT);

  // Set the speed to 100, which is pretty slow

  analogWrite (enable1, 100);

  analogWrite (enable2, 100);

  // light sensors

   pinMode( enable1, OUTPUT);

  pinMode( in1, OUTPUT);

  pinMode( in2, OUTPUT);

  pinMode( enable2, OUTPUT);

  pinMode( in3, OUTPUT);

  pinMode( in4, OUTPUT);

  }

void loop() {

  long distance;

    if (distance > 50 ) { 

      // check the light sensors

     checkLight () ;

   
//If there is more light to the left, go left for a short while

  if (analogRead (leftLDR) > analogRead (rightLDR) ) {
  
// turn left for a certain amount of time reverse

   turnLeft (1000);

   //If there is more light to the right, go right for a short while
   
  } else {
// turn right for a certain amount of time
  turnRight (1000);
}

       else if (distance < 50 ) { 
      // go backward
     goBackward (2000);
       }
       
} // end of loop

// go backward for a certain amount of time
void goBackward(int timeToMove) {

  // left motor

  digitalWrite (in1, LOW);

  digitalWrite (in2, HIGH);

  // Right motor

  digitalWrite (in3, HIGH);

  digitalWrite (in4, LOW);



  delay (timeToMove);
}


// go forward for a certain amount of time

void goForward(int timeToMove) {


  // left motor

  digitalWrite (in1, HIGH);

  digitalWrite (in2, LOW);

  // Right motor

  digitalWrite (in3, LOW);

  digitalWrite (in4, HIGH);


  delay (timeToMove);
}

// turn left for a certain amount of time

void turnLeft(int timeToMove) {


  // left motor

  digitalWrite (in1, LOW);

  digitalWrite (in2, HIGH);

  // Right motor

  digitalWrite (in3, LOW);

  digitalWrite (in4, HIGH);


  delay (timeToMove);
}

// turn right for a certain amount of time

void turnRight(int timeToMove) {

  // left motor

  digitalWrite (in1, HIGH);

  digitalWrite (in2, LOW);

  //Right motor

  digitalWrite (in3, HIGH);

  digitalWrite (in4, LOW);


  delay (timeToMove);
}

// Take a measurement using the ultrasonic discance

// measuring sensor and return the distance in cm





long measureDistance() {

  long duration, distance;


  // measure how far anything is from us

  // send the pulse

  digitalWrite(trigPin, LOW);

  delayMicroseconds(2); // low for 2 microseconds

  digitalWrite(trigPin, HIGH);

  delayMicroseconds(10); // high for 10 microseconds

  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH); // measure the time to the echo

  distance = (duration / 2) / 29.1; // calculate the distance in cm

  return distance;

}



// check the light sensors

void checkLight () {

  if (analogRead (leftLDR) > analogRead (rightLDR) ) {

  // turn left for a certain amount of time reverse

   turnLeft (1000);

  } else {

// turn right for a certain amount of time

  turnRight (1000);
  }
}

***


**After i wrote this coding it gaves me 'checkLight' was not declared in this scope!**
**so i deleted that line and tried to verify again but it gave me this massage 'turnLeft' was not declared in this scope, so i went back and review it and i wrote turnLeft (int 1000) then there was an erorr again massage saying " expected primary-expression before 'int' "**
**I add void befor it but it gave me " expected ',' or '...' before numeric constant " and i didn't know what's that mean..**


***

// Control pins for the right half of the H-bridge
const int enable2 = 9; // PWM pin for speed control
const int in3 = 8;
const int in4 = 7;

//other half
const int enable1 = 6; // PWM pin for speed control
const int in1 = 4;
const int in2 = 2;

// ultrasonic distance measuring sensor
const int trigPin = 12;
const int echoPin = 11;

// light sensor
const int leftLDR = A0;
const int rightLDR = A2;

const int turnLeft = 0;

const int turnRight = 0;


void setup() {

  Serial.begin (9600);

  // pins for the ultrasonic distance measuring sensor
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // motors
  pinMode( enable1, OUTPUT);
  pinMode( in1, OUTPUT);
  pinMode( in2, OUTPUT);

  pinMode( enable2, OUTPUT);
  pinMode( in3, OUTPUT);
  pinMode( in4, OUTPUT);

  // Set the speed to 100, which is pretty slow
  analogWrite (enable1, 100);
  analogWrite (enable2, 100);

  // light sensors
   pinMode( enable1, OUTPUT);
  pinMode( in1, OUTPUT);
  pinMode( in2, OUTPUT);
 
  pinMode( enable2, OUTPUT);
  pinMode( in3, OUTPUT);
  pinMode( in4, OUTPUT);

  
  }

void loop() {

  long distance;

 

    if (distance > 50 ) { 
      // check the light sensors
   
     
//If there is more light to the left, go left for a short while

  if (analogRead (leftLDR) > analogRead (rightLDR) ) {
  // turn left for a certain amount of time reverse
 turnLeft; delay ( 1000);

   //If there is more light to the right, go right for a short while
   
  } else {
// turn right for a certain amount of time
  turnRight; delay (1000);
}

    }       else if (distance < 50 ) { 
      // go backward
     goBackward (2000);
       }
       
} // end of loop

// go backward for a certain amount of time
void goBackward(int timeToMove) {

  // left motor
  digitalWrite (in1, LOW);
  digitalWrite (in2, HIGH);
  // Right motor
  digitalWrite (in3, HIGH);
  digitalWrite (in4, LOW);

  delay (timeToMove);
}

// go forward for a certain amount of time
void goForward(int timeToMove) {

  // left motor
  digitalWrite (in1, HIGH);
  digitalWrite (in2, LOW);
  // Right motor
  digitalWrite (in3, LOW);
  digitalWrite (in4, HIGH);

  delay (timeToMove);
}

// turn left for a certain amount of time
void turnLeft (int timeToMove) {

  // left motor
  digitalWrite (in1, LOW);
  digitalWrite (in2, HIGH);
  // Right motor
  digitalWrite (in3, LOW);
  digitalWrite (in4, HIGH);

  delay (timeToMove);
}

// turn right for a certain amount of time
void turnRight (int timeToMove){

  // left motor
  digitalWrite (in1, HIGH);
  digitalWrite (in2, LOW);
  //Right motor
  digitalWrite (in3, HIGH);
  digitalWrite (in4, LOW);

  delay (timeToMove);
}

// Take a measurement using the ultrasonic discance
// measuring sensor and return the distance in cm
// no error checking takes place

long measureDistance() {
  long duration, distance;

  // measure how far anything is from us
  // send the pulse
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2); // low for 2 microseconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10); // high for 10 microseconds
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH); // measure the time to the echo
  distance = (duration / 2) / 29.1; // calculate the distance in cm
  return distance;
}

// check the light sensors
void checkLight () {
  if (analogRead (leftLDR) > analogRead (rightLDR) ) {
 
  }

}

***

    


**I tried to change things to fix the problem but it gave me this massahe "' turnLeft' cannot be used as a function "**
**I changed the erorr to  turnLeft; delay ( 1000); and it works but it gave anther error another place which was "  'void turnLeft(int)' redeclared as different kind of symbol "** 

and it finally worked when I deleted 

const int turnLeft = 0;

const int turnRight = 0;

I put it earlier because the monitor told me to try it that way..  