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

0 to 500. Map function: x :  500 - (x - 250) * 500 / 150   y: (x - 250) *500 / 250. It's better to do it on the Arduino side, so we won't send unnecessary information over the serial port.

**5. How often do you need to be sending data from the Arduino?**

We are integrating the button to control whether the drawing should occur on the canvas or not, and the limit a continues drawing should be above 60 fps when human cannot distinguish the continuity, therefore, the 10ms is a reasonable time interval for sending the data.

**6. Include a copy of the Arduino code, and a copy of your Server and client side code.**
```c++
//Arduino Code
```
```c++
//Server Code
```
```c++
//Client Code
```

## Part C. Make it yours

**1. Upload video of your Etch-a-Sketch in action, being used by someone else in the class!**

Video