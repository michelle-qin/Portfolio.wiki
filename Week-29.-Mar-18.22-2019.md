This week, I am working on eliminating the pause/delay in the Ball Rotation's cycle. We want it to flow in one continuous cycle. 

Yesterday, Mr. Harlow and I hooked up a logic analyzer to the board and we noticed that if we create a for loop that runs between the values of 330 and 360, the rotation is static (it doesn't move). This might be helpful... so I will try to implement this in my code. 

My current code:
//BALLROTATION by Michelle//

#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();

bool sensor_passed = false;
int num_of_cycles = 0;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  Serial.println("Hello");
  pwm.begin();
  pwm.setPWMFreq(50);
}

void loop() {
  // put your main code here, to run repeatedly:
  int sensor_outside = digitalRead(5);
  int sensor_inside = digitalRead(6);

  if (sensor_inside == 1) {    //no metal
    pwm.setPWM(0, 1024, 3072);
    Serial.println(sensor_inside);
  }
  else {    // sensor_inside = 0
    Serial.println(sensor_inside);
    if (sensor_outside == 0) { // 0 = metal
      sensor_passed = true;
      while (sensor_passed == true) {
        pwm.setPWM(0, 1024, 3072);
        Serial.println(sensor_inside);
        delay(400);
        if (sensor_inside == 0) {
          sensor_passed = false;
        }
      }                 
      pwm.setPWM(0, 0, 4096);
      delay(500);
    }
    else {
      pwm.setPWM(0, 0, 4096);
      delay(500);
    }
  }
}

void updateSensorReading() {
  int sensor_inside = digitalRead(6);
  while (sensor_passed = true) {
    Serial.println(sensor_inside);
    pwm.setPWM(0, 1024, 3072);
    Serial.println("Hello");
    if (sensor_inside == 0) {
      sensor_passed = true;
    }
    else {
      sensor_passed = false;
    }
  }
  pwm.setPWM(0, 0, 4096);
  sensor_passed = false;
  delay(5000);
}