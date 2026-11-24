![](bbox=[0.19, 0.11, 0.77, 0.42])

When you don't have a fill color, the rectangle is transparent; that's how you can see a corner of the yellow rect100.

We can move shapes around in a window (§14.2.3). For example:

```
rect11.move(400,0);        // to the right of rect21
rect11.set_fill_color(Color::white);
win12.set_label("rectangles 2");
```

This produces

![](bbox=[0.19, 0.62, 0.77, 0.94])