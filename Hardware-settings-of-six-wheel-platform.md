## Needed things
- six-wheel car platform
- motor driver x 3
- Arduino
- Raspberry Pi
- cables
- 12V battery
- 5V battery
- USB cable for Arduino
- Wifi module for Raspberry Pi

int pwmPin0 = 3;
int pwmPin1 = 5;
int pwmPin2 = 6;
int pwmPin3 = 9;
int pwmPin4 = 10;
int pwmPin5 = 11;
int INaPin0 = 2;
int INbPin0 = 4;
int INaPin1 = 7;
int INbPin1 = 8;
int INaPin2 = 12;
int INbPin2 = 13;
int INaPin3 = A5;
int INbPin3 = A4;
int INaPin4 = A3;
int INbPin4 = A2;
int INaPin5 = A1;
int INbPin5 = A0;
##1. Connect Motor drivers and Arduino
Pin name of motor driver is like below.
![motor_driver_pin](images/motor_driver_pin.jpg)
| Arduino Pin | Motor Driver number | Motor Driver Pin |
|:-----------:|:------------:|:------------:|
|      3      |       1      |    PWM0      |