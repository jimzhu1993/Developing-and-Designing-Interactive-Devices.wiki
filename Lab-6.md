# Make an Etch-a-Sketch!
## Overview

### In The Report 


## Part A. Node Canvas


1. Where in this code does the drawing occur?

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

2. What are the inputs to the drawing function?

```c++
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
```

3. How can the screen be cleared?

When the server receives reset signal and the following function is called to clear the canvas.
```c++
        socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
              firstMessage=true;
              ctx.clear();
            }
```