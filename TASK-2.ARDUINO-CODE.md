## CODE
#include<Servo.h>

Servo MyServo;//create servo object to control cttter

int pos=0;

void setup() 

{

  myservo.attach(5);//attaches the servo on pin 5 to the servo object 

  pinMode(7,OUTPUT);//attach dc motor to pin 7

  pinMode(8,OUTPUT);//connect stepper motor to pin 8

  pinMode(9,OUTPUT);//connect stepper motor to pin 9

   // loop over the pin array and set them all to output:

  for (int thisLed = 0; thisLed < ledCount; thisLed++) {

    pinMode(ledPins[10], OUTPUT);

  }

   Serial.begin(9600);

}


void loop()// the loop function runs over and over again forever

{

  for(int i=0;i<1000;i++)

  {

    digitalWrite(7, HIGH); 

    
  for (pos = 0; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees

    // in steps of 1 degree

    MyServo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

  }

  for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees

    MyServo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

  }  


 // read the potentiometer:

  int sensorReading = analogRead(analogPin);

  // map the result to a range from 0 to the number of LEDs:

  int ledLevel = map(sensorReading, 0, 1023, 0, ledCount);


  // loop over the LED array:

  for (int thisLed = 0; thisLed < ledCount; thisLed++) {

    // if the array element's index is less than ledLevel,

    // turn the pin for this element on:

    if (thisLed < ledLevel) {

      digitalWrite(ledPins[10], HIGH);

    }

    // turn off all pins higher than the ledLevel:

    else {

      digitalWrite(ledPins[10], LOW);

    }

  }

for (pos = 60; pos <= 120; pos += 1) { // goes from  degrees to  degrees

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

}

  for (pos = 120; pos >= 60; pos -= 1) { // goes from  degrees to  degrees

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

  }

                   
}
  
