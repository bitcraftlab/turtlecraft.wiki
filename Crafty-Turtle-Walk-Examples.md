# Crafty Turtle Walk Examples
 
Below are a couple of examples for the Crafty Turtle.  
They show how to create patterns using only relative **walk** and **turn** moves.
 
### Spirograph

This example uses recursion to create circles of circles of circles …

![front](crafty-turtle-examples-spirograph.png)

    function spirograph(rlist, s, iter) {
      iter = iter || 0;
      if(iter < rlist.length) {
        var radius = rlist[iter];
        var n = Math.round(radius * Math.PI * 2 / s );
        for(var i=0; i<n; i++) {
          f(s);
          l(1/n);
          spirograph(rlist, s, iter+1);
        }
      }
    }

    moveTo(100, 200);
    spirograph([90, 5, 50], 8, 0);



### Circles

The code for this example is already quite complex.

![front](crafty-turtle-examples-circles.png)

    // random function
    function rand(rmin, rmax) {
      return rmin + Math.random() * (rmax-rmin);
    }

    // randomize circle params
    function randomize() {
      s0 = 4;
      r0 = rand(100, 200);
      x0 = rand(s0 + r0, s0 + 600);
      y0 = rand(s0 + r0/2, s0 + 400 - r0/2);
    }

    // cross stitch
    function x(s) {
      var a = 1/8;
      var d = s * Math.sqrt(2);
      r(a); f(d); 
      r(3*a); f(s);
      r(3*a); f(d); 
      r(a);
    }

    // circle of alternate stitches
    function circle(stitch1, stitch2) {
       var n = Math.round((r0 * Math.PI) /s0/2);
       var angle = 1/n/2;
       turnTo(0);
       for(var j = 0; j < n; j++) {
        r(angle); 
        stitch1(s0); 
        r(angle); 
        stitch2(s0);
      }
      stitch1(s0);
    }


    // first circle
    randomize();
    moveTo(x0, y0);
    circle(x, f);

    // more circles!
    for(var i = 0; i < 8; i++) {
      randomize();
      lineTo(x0, y0);
      circle(x, f); 
    }


### Tentacles

And here a more organic variant of the circles example.

![front](crafty-turtle-examples-tentacles.png)

    // random function
    function rand(rmin, rmax) {
      return rmin + Math.random() * (rmax-rmin);
    }

    // randomize tentacle params
    function randomize() {
      s0 = 6;
      l0 = rand(400, 600);
      x0 = rand(s0 + r0, s0 + 600);
      y0 = 400;
      delta = 0.98;
    }

    // cross stitch
    function x(s) {
      var a = 1/8;
      var d = s * Math.sqrt(2);
      r(a); f(d); 
      r(3*a); f(s);
      r(3*a); f(d); 
      r(a);
    }

    // tentacle of alternate stitches
    function tentacle(stitch1, stitch2) {
      var n = l0/s0/2; 
      var angle = 1/n;
      turnTo(0.5);
      for(var j=0; j<n-1; j++) {
        s0 *= delta;
        r(angle * rand(-1,1)); stitch1(s0);
        r(angle * rand(-1,1)); stitch2(s0);
      }
      stitch1(s0);
    }

    // first tentacle
    randomize();
    moveTo(x0, y0);
    tentacle(x, f);

    // more tentacles!
    for(var i=0; i<30; i++) {
      randomize();
      lineTo(x0, y0);
      tentacle(x, f);
    }

