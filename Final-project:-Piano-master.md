### Team Members

Yuxiang Zhu (yz2329)<br>
Fuyuzhen Peng (fp73)<br>
Yuhui Dai (yd229)


## Design point of view (what are you designing the interactive device for)

We are designing a simple piano that will teach users how to play the piano through a LED matrix interface that indicates when to press what key to produce sounds. Learning how to play piano traditionally is expensive, one could hire a teacher, or purchase a keyboard and learn how to play it online. Our goal is to provide a cheap and fun way to learn how to play some simple tunes on a piano through a cardboard keyboard and a LED gaming interface.

To produce sound, we use direct files we downloaded from online to produce each node. For the LED display, we purchased a LED matrix and followed the online tutorial to adjust our design. Arduino connects to the physical keys, and the board is laser-cut cardboard.

## Verplank diagram
![](https://camo.githubusercontent.com/79abc0059918c5ffa09d791673966cba625fc6f8/68747470733a2f2f64326d787565667165616137736a2e636c6f756466726f6e742e6e65742f735f303544423431333434444130394338384444364233363744324332363838393835423742364232434141454545304443454333313143444536303945413443465f313532353838393838393634325f6469616772616d2e6a7067)

## Photos of paper prototype
![](https://camo.githubusercontent.com/7be0320b478bb97d39c19b8c9c17d0d3c5bd76e8/68747470733a2f2f64326d787565667165616137736a2e636c6f756466726f6e742e6e65742f735f303544423431333434444130394338384444364233363744324332363838393835423742364232434141454545304443454333313143444536303945413443465f313532353838393834363636305f70617065722e6a7067)

## Illustrator file of the piano design
![](https://camo.githubusercontent.com/6ea7cf729392cf0304e692fbf8a8295d4be0c783/68747470733a2f2f64326d787565667165616137736a2e636c6f756466726f6e742e6e65742f735f303544423431333434444130394338384444364233363744324332363838393835423742364232434141454545304443454333313143444536303945413443465f313532353839303232373435305f76312e706e67)
<br>
Left: v1, Right: v2 (more compact, shorter key travel)
## Arduino prototype
![](https://camo.githubusercontent.com/12c1c3b74d1d75839b69c8cfda3f65d3f7070ce1/68747470733a2f2f64326d787565667165616137736a2e636c6f756466726f6e742e6e65742f735f303544423431333434444130394338384444364233363744324332363838393835423742364232434141454545304443454333313143444536303945413443465f313532353839303337303130375f494d475f353335392e4a5047)
## The final product
![](https://camo.githubusercontent.com/9ee4376ddf9d92a3bed9263a5f3b09d44c8300f1/68747470733a2f2f64326d787565667165616137736a2e636c6f756466726f6e742e6e65742f735f303544423431333434444130394338384444364233363744324332363838393835423742364232434141454545304443454333313143444536303945413443465f313532353839303433363439375f66696e616c2e6a7067)<br>
[Video demo #1](https://www.youtube.com/watch?v=2c9gF6KT3w8&feature=youtu.be)<br>
[Video demo #2](https://www.youtube.com/watch?v=6voOkVceP9g&feature=youtu.be)

## State diagram
![](https://camo.githubusercontent.com/070d322041e4581a43a7155e8c1ef69fa79e9e85/68747470733a2f2f64326d787565667165616137736a2e636c6f756466726f6e742e6e65742f735f303544423431333434444130394338384444364233363744324332363838393835423742364232434141454545304443454333313143444536303945413443465f313532353839303531373635315f6469616772616d2e6a7067)<br>

We used 2 raspberry pi to power our design. One connects the Arduino (which connects to the physical keyboard) to the speaker, thus producing better sound. Another Pi powers the LED display to create gaming effect, which indicates to users which key to press.

## Project code
**sensor code**<br>

```c++
const int doPin = 8;
const int rePin = 9;
const int miPin = 10;
const int faPin = 4;
const int soPin = 5;
const int laPin = 6;
const int tiPin = 7;
const int b1Pin = 2;
const int b2Pin = 3;
const int b3Pin = 11;
const int b4Pin = 12;
const int b5Pin = 13;

int ready_for_next_note = true;

String notes[12] = { "DO", "B1", "RE", "B2", "MI", "FA", "B3", "SO", "B4", "LA", "B5", "TI"};

void setup() {
  Serial.begin(115200);
}

void play_note(int note, bool ready_for_next_note){
  if (digitalRead(note) == HIGH && ready_for_next_note){
    ready_for_next_note = false;
    Serial.println(notes[note-2]);
  }
}

void check_ready(){
  ready_for_next_note = true;
  for(int i = 2; i<= 13; i++){
    if (digitalRead(i) == HIGH){
      ready_for_next_note = false;    
    }
  }
}

void loop() {
  for(int i = 2; i<= 13; i++){
    play_note(i, ready_for_next_note);
  }
  check_ready();
  delay(30);
}
```
**python code** <br>
```python
import pygame
import pygame.midi
import pygame.mixer
from time import sleep
import RPi.GPIO as GPIO
from sys import exit
import serial
from playsound import playsound


port = serial.Serial("/dev/ttyUSB0", baudrate=115200)
pygame.mixer.init(48000, -16, 1, 1024)

print "Songs Ready."

while True:

   try:
      rcv = port.readline()[:2]
      print rcv
      if (rcv == "DO"):
         pygame.mixer.music.load("newsounds/Do.mp3")
         pygame.mixer.music.play()
      if (rcv == "RE"):
         pygame.mixer.music.load("newsounds/Re.mp3")
         pygame.mixer.music.play()
      if (rcv == "MI"):
         pygame.mixer.music.load("newsounds/Mi.mp3")
         pygame.mixer.music.play()
      if (rcv == "FA"):
         pygame.mixer.music.load("newsounds/Fa.mp3")
         pygame.mixer.music.play()
      if (rcv == "SO"):
         pygame.mixer.music.load("newsounds/So.mp3")
         pygame.mixer.music.play()
      if (rcv == "LA"):
         pygame.mixer.music.load("newsounds/La.mp3")
         pygame.mixer.music.play()
      if (rcv == "TI"):
         pygame.mixer.music.load("newsounds/Ti.mp3")
         pygame.mixer.music.play()
      if (rcv == "B1"):
         pygame.mixer.music.load("newsounds/B1.mp3")
         pygame.mixer.music.play()
      if (rcv == "B2"):
         pygame.mixer.music.load("newsounds/B2.mp3")
         pygame.mixer.music.play()
      if (rcv == "B3"):
         pygame.mixer.music.load("newsounds/B3.mp3")
         pygame.mixer.music.play()
      if (rcv == "B4"):
         pygame.mixer.music.load("newsounds/B4.mp3")
         pygame.mixer.music.play()
      if (rcv == "B5"):
         pygame.mixer.music.load("newsounds/B5.mp3")
         pygame.mixer.music.play()
   except KeyboardInterrupt:
      exit()
```