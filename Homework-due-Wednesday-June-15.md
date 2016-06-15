hello,

After reading the Serial.print() reference Read the Serial.println() reference, I wasn't clear how write the coding I saw the example but I didn't know how to re write them to Print the average of the readings and Print the maximum of the readings. I knew that the different between print() and printIn() is the printIn ()  followed by a carriage return character (ASCII 13, or '\r') and a newline character (ASCII 10, or '\n'). and the print Prints data to the serial port as human-readable ASCII text. 
Me and my sister tried to lookup some people coding to see how it might be but we couldn't figure out how write it..

we tried to continue on what we have started in class..


*** 

const int numberOfReadings = 600;
int measurements[numberOfReadings] ;
const int ldrPin = A0;
int average = 0;                // the average
int maximum = 0;
int even = 0;


void setup() {
  Serial.begin(9600);
}
 
 
void loop() {
 
  for (int readings = 0; readings < numberOfReadings; readings++) {
    measurements[readings] = analogRead(ldrPin);
    delay(1);
  }
 
 
  // calculate the average
  int sum = 0;
 
  for (int readings = 0; readings < numberOfReadings; readings++) {
    sum = sum + measurements[readings];
  }
 
  int average = sum / numberOfReadings;
 
  // what's the difference between print() and println()?
  //printIn() followed by a carriage return character (ASCII 13, or '\r') and a newline character (ASCII 10, or '\n').
  
  Serial.print("the highest reading is ");
  Serial.println(measurements[highestReading()]);

    int maximum = sum / numberOfReadings;

    
 
  
  Serial.print("the highest reading is ");
  Serial.println(measurements[highestReading()]);
}
 
// return the index of the highest reading
// if there are multiple readings return one of them
int highestReading() {
 
  int latestHighestReading = 0;
 
  for (int readings = 0; readings < numberOfReadings; readings++) 
  { 
    if (measurements[readings] > measurements[latestHighestReading]) 
    {
      latestHighestReading = readings;
    }
  }
  return latestHighestReading;


