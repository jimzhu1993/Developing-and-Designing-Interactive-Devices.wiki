# Lab #5
## Data logging with Rpi and Arduino
## Part A. Writing to the Serial Monitor
**a. Based on the readings from the serial monitor, what is the range of the analog values being read?**

0 - 1023

**b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have**(hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?

10 bits. 10 bits.

## Part B. Voltage Varying Sensors

### 1. IR Distance Sensor

**a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?**

The voltage increase rapidly when the object is within 5 cm to the sensor, but once reach 5 cm, the voltage starts to decrease exponentially. ![](https://github.com/jimzhu1993/Developing-and-Designing-Interactive-Devices/blob/master/lab%205%20diagram.jpg)

### 2. Accelerometer

**a. Include your accelerometer read-out code in your write-up.**

## Part C. Count/Time-Based Sensors

### 1. Rotary Encoder