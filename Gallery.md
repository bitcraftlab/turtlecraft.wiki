<img src="http://i.imgur.com/Z8vr58F.png" align="right"> [Swirl necklace](http://forresto.github.com/turtle-svg/#code/JY7BCoMwEETv+Yo5plUwrVQo6rWnHvsDwSYQiK5soh6K/94Y9zTMewy7akbYHHv0sMs0REeTDNHMoYTVwwU/AVhiyDWZrlctXJd5CkVxciAuPL2NjfJWZYgC7kzXY6XN0kireRFvmr/ykbtd7K0QR/8heVeqRK1UIqKqMC4+utmbALKoodlgIPIifyuf6Uo0TZPsPw==)

    var swirl = function(steps, fac) {
      for (var i=0; i<steps; i++) {
        turnLeft(1/steps + i/steps*fac);
        moveForward(5);
      }
    };
    
    moveTo(200, 300);
    
    // multiples of 3 are cool
    swirl(9999, 666);

<img src="http://i.imgur.com/mbqdAIc.png" align="right"> [Groovy pentagon](http://forresto.github.com/turtle-svg/#code/JY07CoBADET7PcWUkRWNhdXqYcQPBERl46cQ7+4au2HeG+bsIvSSOKPFdCz9LutCuo+b5lAZRs1wO2BaI+hMrrQcII0ZKXj/82SQZMHSTFVpU3hwwcy1gcc9wdkVVTVzjq9+AQ==)

    var swirl = function(steps, sides) {
      for (var i=0; i<steps; i++) {
        f(i);
        l(1/sides + 0.0005);
      }
    };
    swirl(1500, 5);

[A random walk that tiles](http://forresto.github.com/turtle-svg/#code/hc2xDoIwEAbgvU/xj0WkFBMn0UHFSYwx7oYEiB1oTSkIMby7FQYT0Xi54fLnvjvfx1FnZYlNvIWL6HCOTjAKupKM5ErTOtEQS76ACANuyw6u6+BBAFNpuc9yQzkLvDgxV6YTmaqCOhPOZs7CrhSqznZK3xOd0qBPbIsc9HJTpTBCSdZghTnnw8lBrFvq2WgK3pNuZNqvxoIX+2EahPgUf56MgV1/f+gIeQI=)

```
for(var i=0; i<10000; i++) {
  turnLeft(0.1-Math.random()*0.2);
  moveForward(1);
  
  if (_position.x > 500) {
    moveBy(-500, 0);
  }
  if (_position.y > 500) {
    moveBy(0, -500);
  }
  if (_position.x < 0) {
    moveBy(500, 0);
  }
  if (_position.y < 0) {
    moveBy(0, 500);
  }
}
```