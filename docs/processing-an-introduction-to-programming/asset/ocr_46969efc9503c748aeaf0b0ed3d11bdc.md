![](bbox=[0.442, 0.086, 0.558, 0.148])

Our current program is

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);
```

When we run this program, we see on the canvas a square with a side length of 75 pixels.

![](bbox=[0.432, 0.348, 0.558, 0.428])

The console output

75

also demonstrates that the value currently stored in our size variable is 75. We can visualize this variable as

![](bbox=[0.432, 0.568, 0.558, 0.608])

Once we have declared, initialized, and used a variable, we are also able to reassign a new value to our variable as many times as we would like to do so within a single program. To illustrate, let's make some additions to our program so that, after drawing the current square that has a side length of 75 pixels, it then draws a second square that has a smaller side length, 50 pixels:

![](bbox=[0.432, 0.748, 0.558, 0.832])

As we'll see, we are able to draw this second square with a side length of 50 pixels simply by reassigning a new int value, 50, to our side variable and then reusing the side variable in our calls to the rect() and println() functions.