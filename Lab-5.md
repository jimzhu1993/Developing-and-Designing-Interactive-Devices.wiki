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

The voltage increase rapidly when the object is within 5 cm to the sensor, but once reach 5 cm, the voltage starts to decrease exponentially. 
![](https://github.com/jimzhu1993/Developing-and-Designing-Interactive-Devices/blob/master/lab%205%20diagram.jpg)
The result matchs the datasheet, but the value is a little bit off.

### 2. Accelerometer

**a. Include your accelerometer read-out code in your write-up.**
![](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521501402136_Screen+Shot+2018-03-19+at+7.14.59+PM.png)
```c++
#include <LiquidCrystal.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// these constants describe the pins. They won't change:
const int xpin = A1;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A3;                  // z-axis (only on 3-axis models)

void setup() {
  Serial.begin(9600);
  lcd.begin(16, 2);
}

void loop() {
  printToSerialMonitor();
  lcd.setCursor(0, 0);
  lcd.print("x:");
  lcd.setCursor(2, 0);
  lcd.print(analogRead(xpin));
  lcd.setCursor(8, 0);
  lcd.print(" y:");
  lcd.setCursor(10, 0);
  lcd.print(analogRead(ypin));
  lcd.setCursor(0, 1);
  lcd.print(" z:");
  lcd.print(analogRead(zpin));
}

void printToSerialMonitor() {
  Serial.print("x: ");
  Serial.print(analogRead(xpin));
  Serial.print("\t");
  Serial.print("y: ");
  Serial.print(analogRead(ypin));
  Serial.print("\t");
  Serial.print("z: ");
  Serial.print(analogRead(zpin));
  Serial.println();
}
```

## Part C. Count/Time-Based Sensors

### 1. Rotary Encoder

![](https://github.com/jimzhu1993/Developing-and-Designing-Interactive-Devices/blob/master/Rotary%20Encoder.jpeg)
![Output](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521140026323_Screen+Shot+2018-03-15+at+2.52.14+PM.png)

## Part D. Logging values to the EEPROM and reading them back

### 1. Design your logger

**a. Turn in a copy of your final state diagram.**

![](https://github.com/jimzhu1993/Developing-and-Designing-Interactive-Devices/blob/master/state_diagram.jpeg)

### 2. Reading and writing values to the Arduino EEPROM

**a. How many byte-sized data samples can you store on the Atmega328? b. How would you get your analog data from the ADC to be byte-sized?**

Video