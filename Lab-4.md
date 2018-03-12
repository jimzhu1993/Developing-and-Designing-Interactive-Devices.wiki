# Make a Digital Timer!
## 1. Blinking LEDs with Arduino
### Part A. Revisiting Blink
### 1. Blinking LEDs with Arduino

**a. What line(s) of code do you need to change to make the LED blink (like, at all)?**

We need to add `int led_Pin = 9;` in setup function and replace all `LED_BULTIN` with `led_Pin`.

**b. What line(s) of code do you need to change to change the rate of blinking?**

We need to change `time` in delay function.

**c. What circuit element would you want to add to protect the board and external LED?**

A resistor.

### 2. Digitally toggle LEDs on and off using the Arduino

**a. Which lines do you need to modify to correspond with your button and LED pins?**

Change the number of the LED pin to `int ledPin = 9;`

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**

