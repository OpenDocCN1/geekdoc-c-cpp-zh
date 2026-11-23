```
fill(0, 0, 0);
ellipse(column, row, 10, 10);
```

When we run this program, a circle is drawn at a random location on the canvas,

![](bbox=[0.38, 0.18, 0.61, 0.33])

and its pixel column and pixel row are displayed in the console:

```
Column: 96 Row: 53
```

Now, let's use a while loop so that the circles are drawn repeatedly on the canvas until a circle's pixel location is outside the square target. For this, we need to wrap a while statement around the four statements that pick the random pixel location and draw the circle:

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;

while ( )
{
    column = int( random(width) );
    row = int( random(height) );
    println("Column: " + column + " Row: " + row );

    fill(0, 0, 0);
    ellipse(column, row, 10, 10);
}
```

What shall we use as the loop condition of our while statement? Because the side length of our square is 180 and the radius of the ball is 5, and 180 + 185 equals 185, let's consider the ball to be touching the target as long as the ball's pixel column location is less than 185,