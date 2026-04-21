//# Servo-Motor
//This the code on how to use a servoMotor

#include <ESP32Servo.h>

Servo myServo;
//int i = 1;

const int SERVO_PIN = 13;  // Change to your GPIO pin

void setup() {
  myServo.attach(SERVO_PIN);
}

void loop() {
  // Sweep to 90 degrees
  myServo.write(180);
  delay(1000);

  // Return to 0 degrees
  myServo.write(0);
  delay(1000);

}
