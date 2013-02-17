The **crafty turtle** is a turtle for computational design of **hand embroidery**.

The turtle can either walk on the front or on the back side of the canvas.  
Every **move** command corresponds to pushing the needle through the canvas
at the given position.

## Introduction

### Running Stitch

The [[Running Stitch|http://en.wikipedia.org/wiki/Running_stitch]] is the most simple stitch:

    moveForward(50);
    moveForward(50);
    moveForward(50);

Or simply:

    f(50); f(50); f(50);

### Cross-Stitch

The cross stitch is more complicated.  
Here we use a function that creates three forward moves, interspersed by rotations:

    function x(s) {
      var a = 1/8;
      var d = s * Math.sqrt(2);
      r(a); f(d); 
      r(3*a); f(s);
      r(3*a); f(d); 
      r(a);
    }

(Note that **d** is the length of the diagonal stitch)

Now we can simply type:

    x(50); x(50); x(50);

This creates three cross stitches in a row.  
Since each cross stitch is made up of 3 moves, we always end up on a different
side of the canvas after each cross-stitch.

To obtain a sequence of evenly spaced cross stitches, we can simply add a running stitch
after every cross-stitch like this:

    x(50); f(10); x(50); f(10); x(50);

Here is what you get:

| Front View                  | Back View                  |
| --------------------------- | -------------------------- |
|![front view](xxx-front.png) | ![back view](xxx-back.png) |


