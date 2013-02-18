# Crafty Turtle Plot Examples

These examples show how to create embroidery patterns from mathematical functions using the **moveTo** function.  
With **moveTo** you can tell the crafty turtle exactly where you want it to go.

### Circle Curve
    
    sin = Math.sin;
    cos = Math.cos;
    PI = Math.PI;
    
    var fx = function(t) {
      return 100 + 80 * sin(t);
    };
    
    var fy = function(t) {
      return 100 + 80 * cos(t);
    };
    
    // move to starting point
    moveTo(fx(0), fy(0));
    
    // plot the function
    for(var t = 0; t < 2 * PI; t += 0.1) {
      lineTo(fx(t), fy(t));
    }

### Spirograph Curve

    sin = Math.sin;
    cos = Math.cos;
    PI = Math.PI;
    
    n = 20;
    
    var fx = function(t) {
      return 200 + 50 * sin(t) + 100 * sin(t/n);
    };
    
    var fy = function(t) {
      return 200 + 50 * cos(t) + 100 * cos(t/n);
    };
    
    // move to starting point
    moveTo(fx(0), fy(0));
    
    // plot the function
    for(var t = 0; t < n * 2 * PI; t += 0.1) {
      lineTo(fx(t), fy(t));
    }
    
### Darth Vader Curve

The two functions above are really harmless.  
Now check out the [Darth Vader Curve](Darth Vader Curve Example) if you dare.
