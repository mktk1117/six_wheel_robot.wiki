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

## Hardware architecture
The whole architecture is like this.
![](images/system_hardware.png)
##1. Connect Motor drivers and Arduino
Pin names of the motor driver are like below.

![motor_driver_pin](images/motor_driver_pin.jpg)

Connect Arduino and motor driver as the table below.

| Arduino Pin | Motor Driver number | Motor Driver Pin |
|:-----------:|:------------:|:------------:|
|      3      |       1      |    1PWM      |
|      2      |       1      |    1IN<sub>A</sub>    |
|      4      |       1      |    1IN<sub>B</sub>    |
|      5      |       1      |    2PWM      |
|      7      |       1      |    2IN<sub>A</sub>    |
|      8      |       1      |    2IN<sub>B</sub>    |

| Arduino Pin | Motor Driver number | Motor Driver Pin |
|:-------------:|:--------------:|:--------------:|
|      6      |       2      |    1PWM      |
|      12      |       2      |    1IN<sub>A</sub>    |
|      13      |       2      |    1IN<sub>B</sub>    |
|      9      |       2      |    2PWM      |
|      A5      |       2      |    2IN<sub>A</sub>    |
|      A4      |       2      |    2IN<sub>B</sub>    |

| Arduino Pin | Motor Driver number | Motor Driver Pin |
|:-------------:|:--------------:|:--------------:|
|      10      |       3      |    1PWM      |
|      A3      |       3      |    1IN<sub>A</sub>    |
|      A2      |       3      |    1IN<sub>B</sub>    |
|      11      |       3      |    2PWM      |
|      A1      |       3      |    2IN<sub>A</sub>    |
|      A0      |       3      |    2IN<sub>B</sub>    |

## 2. Connect the battery and motors to motor driver
It would be like this.
![arduino_connected](images/arduino_connected.jpg)

## 3. Connect the Raspberry Pi and its battery
### Power source for Raspberry Pi
The gpio pin header is like this.
![raspi_gpio](images/raspi_gpio.png)
Connect 5V battery to this **DC Power 5V** and **Ground**

Reference: [How do I power my Raspberry Pi?](http://www.modmypi.com/blog/how-do-i-power-my-raspberry-pi)

### Connect
Before connection, it would be like this.
![rover_needed](images/rover_needed.jpg)
After connection, if would be like this.
![all_connected](images/all_connected.jpg)

