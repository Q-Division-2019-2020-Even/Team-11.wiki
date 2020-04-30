#include <Servo.h>


Servo myservo;

Servo MyServo;                 // create servo object to control cutter

                // twelve servo objects can be created on most boards


int pos = 0;

void setup() {

pinMode(8, OUTPUT);                 //connect led to pin 8

myservo.attach(10);                 // attaches the servo on pin 10 to the servo object


pinMode(9, OUTPUT);                 //connect led to pin 9

myservo.attach(11);                 // attaches the servo on pin 11 to the servo object


MyServo.attach(10);

pinMode(7, OUTPUT);                 //attach dc motor to pin 7

Serial.begin(9600);

}


// the loop function runs over and over again forever

void loop() {

for(int i=0;i<1000;i++) { digitalWrite(8, HIGH);


for (pos = 0; pos <= 180; pos += 1) {                 // goes from 0 degrees to 180 degrees

// in steps of 1 degree

MyServo.write(pos);                 // tell servo to go to position in variable 'pos'

delay(15);                 // waits 15ms for the servo to reach the position

} for (pos = 180; pos >= 0; pos -= 1) {                 // goes from 180 degrees to 0 degrees

MyServo.write(pos);                 // tell servo to go to position in variable 'pos'

delay(15);                 // waits 15ms for the servo to reach the position

}

}


digitalWrite(LED_BUILTIN, HIGH);                 // turn the LED on (HIGH is the voltage level)

delay(1000);                 // wait for a second

digitalWrite(LED_BUILTIN, LOW);                 // turn the LED off by making the voltage LOW

delay(1000);


for (pos = 0; pos <= 180; pos += 1) {                 // goes from 0 degrees to 180 degrees

// in steps of 1 degree

myservo.write(pos);                 // tell servo to go to position in variable 'pos'

delay(15);                 // waits 15ms for the servo to reach the position

}

for (pos = 180; pos >= 0; pos -= 1) {                 // goes from 180 degrees to 0 degrees

myservo.write(pos);                 // tell servo to go to position in variable 'pos'

delay(15);                 // waits 15ms for the servo to reach the position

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
