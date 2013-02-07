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