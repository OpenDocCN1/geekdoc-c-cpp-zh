will display the values from 0 to 255 in the console:

```
0
1
2
3
:
252
253
254
255
```

Each time this loop repeats, let's draw a vertical line segment from the top of the canvas (row 0) to the bottom of the canvas (row 49):

![](bbox=[0.335, 0.365, 0.675, 0.415])

We'll draw this line segment to the pixel column position equal to the value of the counting variable. To achieve this, we'll insert the following call to the line() function in the body of our for statement:

```
size(256, 50);
for (int count = 0; count <= 255; count = count + 1)
{
    println(count);
    line(count, 0, count, 49);
}
```

When the value of count starts at zero, the following line segment will be drawn:

![](bbox=[0.335, 0.695, 0.655, 0.755])

And, as the value of count progresses toward 255,

![](bbox=[0.335, 0.815, 0.655, 0.905])