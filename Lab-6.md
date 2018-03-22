# Make an Etch-a-Sketch!
## Overview

### In The Report 


## Part A. Node Canvas


1. Where in this code does the drawing occur?

2. What are the inputs to the drawing function?

3. How can the screen be cleared?

When the server receives reset signal and the following function is called to clear the canvas.
```c++
socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    }
```