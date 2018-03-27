# Make an Etch-a-Sketch!
## Overview

### In The Report 


## Part A. Node Canvas


**1. Where in this code does the drawing occur?**

```c++
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    ctx.fillStyle = ctx.strokeStyle = COLOUR;
    ctx.lineWidth = radius;
    ctx.beginPath();  //begin a adrawing
    ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
    ctx.lineTo( newPosition[0],  newPosition[1]); // to
    ctx.stroke(); // and only draw a stroke
    previousPosition=newPosition; // update to the new position.
```

**2. What are the inputs to the drawing function?**

```c++
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
```

**3. How can the screen be cleared?**

When the server receives reset signal and the following function is called to clear the canvas.
```c++
    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
          firstMessage=true;
          ctx.clear();
        }
```

## Part B. Etch a Sketch

**1. Describe which sensors you are using as inputs and why.**

We are using accelerometer and a button as inputs because it works pretty much like the Thinkpad trackpoint and make the drawing easier. 

**2. In what format does the server expect the X & Y values from the Arduino?**

"(string) , (string)"

**3. What else does the Arduino need to do? The sensorCode folder has an almost working example.**

Arduino has to send the inputs to raspberry pi through the serial port.

**4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?**

0 to 500. Map function: x :  1000 - (x - 250) * 100 / 150   y: (x - 250) *1000/ 250. It's better to do it on the client side, so different client can render their drawing differently, because we may have different resolution monitors, so the canvas is in different size.

**5. How often do you need to be sending data from the Arduino?**

We are integrating the button to control whether the drawing should occur on the canvas or not, and the limit a continues drawing should be above 60 fps when human cannot distinguish the continuity, therefore, the 10ms is a reasonable time interval for sending the data, so we don't feel the stroke is jumpy at all.

**6. Include a copy of the Arduino code, and a copy of your Server and client side code.**
```c++
//Arduino Code
const int xPort = A0;
const int yPort = A1;
const int fsrPort = A5;
const int resetPort = 13;

void setup(){
  Serial.begin(115200);
}

void loop(){  
  if (digitalRead(resetPort) == 0) {
    Serial.println("rst");
  } else if (analogRead(fsrPort) < 1000) {
    String x = String(analogRead(xPort));
    String y = String(analogRead(yPort));
    String force = String(analogRead(fsrPort));
    String data = x + "," + y + "," + force;
    Serial.println(data);
    delay(10);
  }
}
```
```c++
//Server Code
var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var serialPort = require('serialport'); // serial library
var readLine = serialPort.parsers.Readline; // read serial data as lines

//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory


// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//


//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new serialPort('/dev/ttyUSB0', {
 baudRate:115200

});
const parser = new readLine({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1], data.split(',')[2]];
    io.emit('new-pos', transmitData);
  }
});
//----------------------------------------------------------------------------//


//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  io.emit('reset'); // call reset to make sure the website is clean

// if you get the 'disconnect' message, say the user disconnected
  io.on('disconnect', function() {
    console.log('user disconnected');
  });
});
```
```c++
//Client Code
var COLOUR =  '#505050';  // This is the drawing color
var radius = 4;           // Constant radio for the line
var socket = io();        // websocket to the server
var previousPosition=[0,0]; // previous position to draw a line from
var ctx = Sketch.create(); //Creating the drawing context
var firstMessage=true;    // What the first message, to start on the first value

    ctx.container = document.getElementById( 'container' ); //reference drawing canvas
    ctx.autoclear= false; // making sure it stays
    ctx.retina='auto';
    ctx.setup = function() { console.log( 'setup' );} // Setup all variables
    ctx.keydown= function() { if ( ctx.keys.C ) ctx.clear();} // handeling keydowns

    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
      // Reference https://stackoverflow.com/a/5092846
      COLOUR = '#'+(Math.random()*0xFFFFFF<<0).toString(16);
    });

    socket.on('new-pos', function(newPosition) { // handling new sensor values

      //TODO: Map the incoming 10-bit numbers to the height and width of the screen.
      // See https://github.com/soulwire/sketch.js/wiki/API for sketch references

      console.log(newPosition);
      var x = 1000 -(newPosition[0] - 250) * 1000 / 150.0
      var y = (newPosition[1] - 250)*1000/250.0;
      var width = Math.max((1000 - newPosition[2]) / 6.0, radius);
      var pos = [x, y];

      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=pos;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = COLOUR;
        ctx.lineWidth = width;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        ctx.lineTo( pos[0],  pos[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=pos; // update to the new position.
       }
    });
```

## Part C. Make it yours

**1. Upload video of your Etch-a-Sketch in action, being used by someone else in the class!**

Add-on Feature:
1. After the reset button is pressed, the color changes randomly.
2. The harder you press the force sensitive resistor, the wider the stroke will be.
[Video](https://drive.google.com/file/d/1I8U2rCxJvacfygdcBfwQ1BKzdsWPsXZ7/view)