
And the following `for` statement will count through each pixel `row` of the canvas:

```
for (int row = 0; row < height; row = row + 1)
{
}
```

![](img/d1536b76dc9068b304a24b0563beff53_374_0.png)

Now, let's `nest` these two `for` statements:

```
size(300, 200);

for (int row = 0; row < height; row = row + 1)
{
    for (int column = 0; column < width; column = column + 1)
    {
    }
}
```

Remember, nesting the two `for` statements in our classroom seat example caused Processing to count through each seat, row by row. In our current program, a similar nesting of `for` statements will cause Processing to count through each pixel `column` number for each pixel `row`. In other words, Processing will count through every pixel location on the canvas, pixel by pixel—column by column, row by row.

![](img/d1536b76dc9068b304a24b0563beff53_374_1.png)

Now, suppose we would like to set each pixel to a random color. We can do this by placing the following two statements inside our nested for statements:

```
size(300, 200);
for (int row = 0; row < height; row = row + 1)
{
  for (int column = 0; column < width; column = column + 1)
  {
    stroke(random(256), random(256), random(256));
    point(column, row);
  }
}
```

When we run this program, we see that Processing does indeed count through each pixel on the canvas, choosing at random a color for each pixel:

![](img/d1536b76dc9068b304a24b0563beff53_375_0.png)

If we would instead like to fill the canvas with little “tiles” that are 5 pixels by 5 pixels, we can modify the program as follows:

```
size(300, 200);
for (int row = 0; row < height; row = row + 5)
{
  for (int column = 0; column < width; column = column + 5)
  {
    fill(random(256), random(256), random(256));
    rect(column, row, 5, 5);
  }
}
```

Now, when we run our program, Processing counts through the column numbers in increments of 5 and through the row numbers in increments of 5, drawing 5-pixel by 5-pixel squares of random colors as it makes its way through the canvas. This produces the following “tiling” effect:

![](img/d1536b76dc9068b304a24b0563beff53_376_0.png)

Next, let's try choosing a larger step and square size, 20 pixels, and turn off stroking:

```
size(300, 200);

for (int row = 0; row < height; row = row + 20)
{
  for (int column = 0; column < width; column = column + 20)
  {
    noStroke();
    fill(random(256), random(256), random(256));
    rect(column, row, 20, 20);
  }
}
```

The tiling now looks something like a quilt:

![](img/d1536b76dc9068b304a24b0563beff53_376_1.png)

We see this result because Processing is now counting through the column numbers in increments of 20 and through the row numbers in increments of 20, drawing 20-pixel by 20-pixel squares of random colors as it makes its way through the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_377_0.png)

In fact, if we substitute a variable for our step size in place of the four specific values we are currently using, then we can allow the user to enter the tile size:

```
import static javax.swing.JOptionPane.*;
size(300, 200);
String input;
input = showInputDialog("Enter tile size:");
int tile;
tile = int(input);
for (int row = 0; row < height; row = row + tile)
{
for (int column = 0; column < width; column = column + tile)
{
noStroke();
fill(random(256), random(256), random(256));
rect(column, row, tile, tile);
}
}
```

Now, when we run our program, the user can enter a tile size:

![](img/d1536b76dc9068b304a24b0563beff53_377_1.png)

Processing then fills the canvas with randomly colored squares of the specified size:

![](img/d1536b76dc9068b304a24b0563beff53_378_0.png)

Processing also has the ability to work with photos, and this technique of using nested `for` statements to step through the canvas, pixel by pixel, can be used to produce some fun and powerful photo manipulation.*

## SUMMARY

- We learned how `for` loops are useful for counting through sequences of numbers.
- We learned how `for` loops are useful for repeating a set of actions a certain number of times.
- We learned how a loop counter variable can be used to count upward or downward.
- We learned how a loop counter variable can be increased (incremented) or decreased (decremented) by 1 or another amount.
- We saw how one `for` statement can be nested inside another `for` statement.

## Exercises

1) Write a `for` statement to produce the following output to the console:

```
1
2
3
4
5
6
```

2) Write a for statement to produce the following output to the console:

```
2
3
4
5
```

3) Write a for statement to produce the following output to the console:

```
2
4
6
8
10
12
```

4) Write a for statement to produce the following output to the console:

```
5
10
15
20
25
30
```

5) Write a for statement to produce the following output to the console:

```
Processing
Processing
Processing
Processing
Processing
Processing
Processing
Processing
Processing
Processing
```

6) Write a for statement to produce the following output to the console:

```
line: 1
line: 2
line: 3
line: 4
line: 5
line: 6
line: 7
line: 8
line: 9
```

7) Write a for statement to produce the following output to the console:

```
50
45
40
35
30
25
20
15
10
5
0
```

8) Write a for statement to output the squares of the integers 1–6 in the console:

```
1
4
9
16
25
36
```

9) Write a for statement to produce the following output to the console:

```
0
20
40
60
80
100
120
140
160
180
200
```

10) Modify the previous program by doing the following:

- a) Set the canvas size to 200 pixels by 200 pixels.

- b) Using the width and height variables, add a call to the line() function inside the body of the for statement so that the following line segments are drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_381_0.png)

11) Modify the call to the line() function in the previous program so that the following line segments are drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_381_1.png)

12) Modify the call to the line() function in the previous program so that the following line segments are drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_381_2.png)

13) Modify the call to the line() function in the previous program so that it instead draws the following horizontal lines on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_382_0.png)

14) Modify the call to the line() function in the previous program so that it instead draws the following vertical line segments on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_382_1.png)

15) Add a second call to the line() function inside the body of the for statement in the previous program so that both horizontal and vertical lines are drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_382_2.png)

16) Write a for statement to produce the following output to the console:

```
30
60
90
120
150
180
```

17) Modify the previous program by doing the following:

- a) Set the canvas size to 200 pixels by 200 pixels.

- b) Add a call to the ellipse() function inside the for statement so that the following circles with diameters of 20 pixels are drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_383_0.png)

18) Write a for statement to produce the following output to the console:

```
150
125
100
75
50
```

19) Modify the previous program by doing the following:

- a) Set the canvas size to 200 pixels by 200 pixels.

- b) Add a call to the rect() function inside the for statement so that the following squares are drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_383_1.png)

20) Write a program to do the following:

- a) Set the canvas size to 200 pixels by 200 pixels.

- b) Then, use a `for` statement to draw five circles with diameters of 20 pixels at random locations on the canvas.

### Sample output

![](img/d1536b76dc9068b304a24b0563beff53_384_0.png)

21) Modify the previous program by inserting a call to the `fill()` function inside the `for` statement so that each circle is drawn with a random fill color.

### Sample run

![](img/d1536b76dc9068b304a24b0563beff53_384_1.png)

22) Modify the `for` statement in the previous program so that 100 circles are drawn instead.

### Sample run

![](img/d1536b76dc9068b304a24b0563beff53_384_2.png)
