
# Batman Logo Fill Stitch Example

![batman logo embroidery](batman-logo-filling-example-large.png)

The [Batman Curve](http://mathworld.wolfram.com/BatmanCurve.html) is limited by a continous curve that can be split into a top curve and a bottom curve, making it a perfect candidate for filling stitch embroidery:
 
To fill the complete curve with embroidery, we slowly move the turtle from left to right, creating vertical stitches between the top and bottom curve.

### How to stitchify it

    // Batman Embroidery
    // @bitcraftlab 2013   
    
    // math functions
    sqrt = Math.sqrt;
    pow = Math.pow;
    abs = Math.abs;
    theta = function(t) { return t > 0 ? 1 : 0; };
    
    // batman logo head line
    function f1(x) {
      var w = 3 * sqrt(1 - pow(x/7, 2));
      var l = (6 * sqrt(10))/7 + (3 + x)/2 -(3 * sqrt(10) * sqrt(abs(4 - pow(x + 1, 2)))) / 7;
      var r = (6 * sqrt(10))/7 + (3 - x)/2 -(3 * sqrt(10) * sqrt(abs(4 - pow(x - 1, 2)))) / 7; 
      var h = (3 * (6 + abs(x - 1/2) + abs(x + 1/2)) - 11 * (abs(x - 3/4) + abs(x + 3/4))) / 2;
      return w + (l - w) * theta(x + 3) + (h - l) * theta(x + 1) + (r - h) * theta(x - 1) + (w - r) * theta(x - 3);
    }
    
    // batman logo bottom line
    function f2(x) {
      var w = 3 * sqrt(1 - pow(x/7,2));
      return (w + sqrt(abs(1 - pow((abs(abs(x) - 2) - 1), 2))) + abs(x/2) - ((3 * sqrt(33) - 7)/112) * pow(x, 2) - 3) / 2 * ((x + 4) / abs(x + 4) - (x - 4) / abs(x - 4)) - w;  
    }
    
    // params
    size = 600;
    s = size/14;
    d = 2;
    
	// stitches between top and bottom
    moveTo(s , 4 * s);
    for(var x = -7; x < 7; x += d/s) {
      var px  = s * (8 + x);
      var py1 = s * (4 - f1(x));
      var py2 = s * (4 - f2(x));
      lineTo(px, py1);
      lineTo(px, py2);
    }

Note that on the back side of the canvas the stitches are parallel to the vertical edge, because we used the same **x** coordinate in both **lineTo** commands. As a result the stitches are slightly slanted on the other side of the canvas, giving rise to a funky Moirée-effect when rendered on screen:

      
| Back | Front |
| ----- | ----- |
| ![back view](batman-back.png) | ![front view](batman-front.png) |

You can play with it [here](http://bitcraftlab.github.com/turtlecraft#code/jVNNj9QwDL3nV7xjwkxJm1YMoiwgJI7c+APpToeO1C/S7LYL2v+OnTa7M6yQ9tLGfs6z/RwLrfHV+s72+NZVbjgfa/cgyPmlOvtbZ0++tRVMmuUABAOd9Q1Od/2tPw/9JKZfzuMG38n7ls+lGIc5OuhYCltN0aZjKXxTe0ueyCG9wh+42t+5Hh6fkOIzMnxAWuKxDDmrtcJ2+Dmgqe0R7bmvRSTAKZMLcQjg3jpw9hxvwNXIDAmoCrnowx5GqXILailIvnuKSpXSB+wgc/osShskMr9A45EakEWkpNAskCoFjUOkdv+lTl5PnVxTY+NumJtvU4Id+EoI1UY9mbtgKnZnHBiDcl1cBrEZyA3Xvak/c50tBc9cVhjUGsw3ZUNAew1kAXAENJdAsgEzndw1kNMIHl8MtRq8H7p/x2peNdZtqlsLknt4EjTGBSO0zsKYoI5aBY6a6OCVz7PJc3YclM4ywz2EfPv1ch6UY3mDDAWbUdki8HCvF2422D+XtEZr/6N1tqMFOv+uqbUiTUvBi8K2zopSHMkw6/ufPC1jU0+oaj/XNa3JMML2x0030Q339Y9BTtij4PJJkNPgJMu2EEtCD2jBR4Tf7gZHPT3rOi7grNzL+/D44zseH7II8LsMS3YBmivQRJBHSKWMpBQRvHSZMP+/);


### How to improve it

If you want the stitches to look equally slanted on both sides of the canvas, you can simply
add a little offset to the second **lineTo** command.


      lineTo(px, py1);
      lineTo(px + d/2, py2);
      

However this is really cheating, and it shows at both ends of the curve:
      
| Front | X-Ray |
| ----- | ----- |
|![front view](batman-front-offset.png) | ![back view](batman-both-offset.png)

Play with it [here](http://bitcraftlab.github.com/turtlecraft#code/jVPBbtswDL3rK3iUlniyZGMp6nUbBuy4235ArpU5gG15slq7G/rvI2UrTToM6MUW+ahH8lFkUsJXE3ozwLe+9u7UWP/E0PmlPoV7b46hMzXoXBUAwAjoTWjh+DDch5MbJjb98gHu4Dt639O5YqObkwOPFTP1lGw8Viy0Nhj0JA4eBPwBb8ODHyDAJ8jhMyi4hbyC5yrmrNcKO/fTQWtNA91psCwRwFHxBTkYwKPxQNkLeAdUDVeQAVbBF3nYgxai2oI6DOIfzlG5EPIAO+AFfhYhNWS8uEDTERvgZaLEUBVJhQAJh0Tt/0udvZ06u6aGjbslbrqNCXZAV2Ko1OJs7qIpyK0oMAUVsrwMIjOSa6p7U3+mOjsMnqmsOKg1mG7yFoHuGlAR8Ai0l0C2ATOe/DVQ4Aie/xlq7UJw/eux6jeNdZvq1gKnHs6CprhoxNZJGB3VEavASRMZvfxlNkVBjoOQSmnqIebbr5eLqBzJG2UoyUzKlpGHer1wk0H+ucI1WvsfjTc9LtDpt8XWyjyvGC0K2VKVFWvQUPm6AFPAbWztBLUNs7W4J24EMzSbcKx3j/aH4xPsoaT6UZGj85x0W5Amwxe0wEeIv90dNHJ6EXZcgNJSMzfx9aeHPD6pBNDDjFt2AeorUCeQZoiljCgVEly7kL6RmgBNz+Av]).


### How to really improve it

The best way to get balanced stitches is to alternate between both functions inside the loop:

    for(var i=0; i<= size/d; i++) {
      var x = -7 + d/s * i;
      var y = (i % 2) ? f1(x) : f2(x);
      var px  = s * (8 + x);
      var py = s * (4 - y);
      lineTo(px, py);
    }

And this is the resulting embroidery:
      
| Front | X-Ray |
| ----- | ----- |
|![front view](batman-front-alternate.png) | ![back view](batman-both-alternate.png)

Play with the live version [here](http://bitcraftlab.github.com/turtlecraft/#code/jVPBjtQwDL3nK3xBSpgpadqKQVuWRUgcufED6TZDK7VNSbPbDmj+HTttZmdASHuJ7GfnxX6OmZTwRfteD/C1r5xta+NODMHPVesfnT76TleQpSoHAEaBXvsGjk/Do2/tMLHpp/NwD98QfUd2yUY7RwDNkulqij6aJfON8RqRyMG9gN/gjH9yA3j4BCk8gII7SEs4l+HNaq2wsz8sNEbX0LWDYZEAjoovyMEAnrUDej2Ht0DVcAUJYBV8kYc9ZEKUW1KHSfz9JSsVQh5gBzzHYxEyg4TnV9FoYgO8iJSYqgKpECDhEKndf6mT11Mnt9SwcTfETbfxgR3QlZAqM3Fxd8EVBCtKjEm5LK6TyA3kGdW9qT9TnR0mz1RWGNSaTDd5g4HuNqBCwGGguQ4kW2BGy90GchzB+Z+hVtZ72/891uxVY92murXAqYeLoDEvOKF1EiYL6ohV4KiJDCh/mU2eE3AQUqmMegjv7dfLeVCO5A0yFORGZYvAQ71eweQQPpe4Rmv/o3a6xwVqfxlsrUjTktGikC9VUbKa0PX/Tx6XsTETVMbPxuCa2BH0UG+6sd4+m++WT7CHgspHQY7WcZKtvcc1aj9uvDXau92LqAu+kdDvrOWEF9v4h0/0z1p4Q90+bPt1tw4kpowLULWkwYewNJfAKeL0nU8Bp8FigSPqNxJy/gM=).

  

    
    