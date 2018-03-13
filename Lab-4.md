# Make a Digital Timer!
## 1. Blinking LEDs with Arduino
## Part A. Revisiting Blink
### 1. Blinking LEDs with Arduino

**a. What line(s) of code do you need to change to make the LED blink (like, at all)?**

We need to add `int led_Pin = 9` in setup function and replace all `LED_BULTIN` with `led_Pin`.

**b. What line(s) of code do you need to change to change the rate of blinking?**

We need to change `time` in delay function.

**c. What circuit element would you want to add to protect the board and external LED?**

A resistor.

### 2. Digitally toggle LEDs on and off using the Arduino

**a. Which lines do you need to modify to correspond with your button and LED pins?**

Change the number of the LED pin to `int ledPin = 9`

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**

```
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  9;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }
}
```
### 3. Fading LEDs on and off using Arduino

**a) Which line(s) of code do you need to modify to correspond with your LED pin?**

There isn't any modification needed.

**b) How would you change the rate of fading?**

Modify the parameter in delay function. e.g. If I want to increase the speed, I change it to `delay(20)`

**c) (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?**

We can make a new function and undo the non-linear relation and make it linear according to the data sheet of diode.

## Part B. Advanced Inputs

### 1. Potentiometer

```
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // turn the ledPin on
  analogWrite(ledPin, sensorValue);
}
```

### 2. Force Sensitive Sensor

**a. What resistance values do you see from your force sensor?**

* When you apply no force, the analog value is 0, which means it has infinite resistance.

* When you apply the largest force you can possible do, the analog value is 1023, which will give a minimum resistance value of 0. 

**b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?)**

It is no linear. According to the data sheet of the FSR, it is more likely to be logarithmic.

**c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?**

We can linearly map analog value from 0 to 1023 to LED's range, which is 0 to 255, by change `analogWrite(ledPin, fadeValue)` to `analogWrite(ledPin, sensorValue/4)` and use the `sensorValue` in Potentiometer code.

## Part C. Writing to the LCD

**a_1. What voltage level do you need to power your display? **

5V

**a_2. What voltage level do you need to power the display backlight?**

3.3V

**b. What was one mistake you made when wiring up the display? How did you fix it?**

I have reversed pin 2,3,4,5 when wiring up the display. Simple fix is to reverse the order to make it right.

**c. What line of code do you need to change to make it flash your name instead of "Hello World"?**

Change `lcd.print("hello, world!")` to `lcd.print("Yuxiang")`

**d. Include a copy of your Lowly Multimeter code in your lab write-up.**

```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

//Fading with Potentiometer
int sensorPin = A0;    // select the input pin for the potentiometer

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
}

void loop() {
  lcd.print(analogRead(sensorPin));
}
```

**e. Include a copy of your FSR thumb wrestling code in your lab write-up.**

Pair-up with Peng Fuyuzhen(fp73)
```
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
int sensor1Pin = A1;
int sensor2Pin = A2;

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
}

void loop() {
  // Turn off the display:
  lcd.setCursor(0, 0);
  lcd.print("P1: ");
  lcd.setCursor(4, 0);
  lcd.print("    ");
  lcd.setCursor(4, 0);
  lcd.print(analogRead(sensor1Pin));
  lcd.setCursor(0, 1);
  lcd.print("P2: ");
  lcd.setCursor(4, 1);
  lcd.print("    ");
  lcd.setCursor(4, 1);
  lcd.print(analogRead(sensor2Pin));
  delay(20);
}
```
## Part D. Timer

**a. Make a short video showing how your timer works, and what happens when time is up!**

**Code**
```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
int count= 0;

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  if (analogRead(A0)!=0){
    count += 1;
  }else{
    if (count != 0){
      count -= 1;
      }
    }
  // set the cursor to column 0, line 1
  // (note: line 1 is the second row, since counting begins with 0):
  lcd.setCursor(0, 0);
  // print the number of seconds since reset:
  lcd.print("Counting down:");
  lcd.setCursor(0, 1);
  lcd.print(count);
  delay(1000);
  if (count == 0){
    digitalWrite(LED_BUILTIN, HIGH);
  }else{
    digitalWrite(LED_BUILTIN, LOW);
    }
}
```
[Video](https://github.com/jimzhu1993/Developing-and-Designing-Interactive-Devices/wiki/Lab-4)

**b. Post a link to the completed lab report to the class Slack.**

[Link](https://github.com/jimzhu1993/Developing-and-Designing-Interactive-Devices/wiki/Lab-4)