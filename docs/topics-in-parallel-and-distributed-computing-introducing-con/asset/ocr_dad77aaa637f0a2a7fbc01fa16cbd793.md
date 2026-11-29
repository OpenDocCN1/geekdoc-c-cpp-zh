```
when 🚩 clicked
set stop to 0
go to x: 13 y: 157
wait until touching color [orange]
set stop to 1

when 🚩 clicked
repeat until stop = 1
  if on edge, bounce
  move 10 steps

when 🚩 clicked
forever if <touching paddle?> and <stop = 0>
  point in direction 180 - direction
  turn pick random -20 to 20 degrees
  move 5 steps
```

# FIGURE 2.4

Code for the Pong ball.

```
when 🚩 clicked
repeat until stop = 1
  set x to mouse x
```

# FIGURE 2.5

Code for the Pong paddle.