In other words, we have created a while statement that never does anything. Most importantly, the value of our loop variable, roll, is never modified inside the body of the loop. Thus, unless the first roll is a 6, this loop condition cannot ever become false, and an infinite loop will result. Remember not to put a semicolon at the end of the first line of a while statement!

# Using the while Statement: A Graphical Example

Let's make a kind of target game using a while statement. Select File > New to start a new program. Save this program as BallTarget.

![](bbox=[0.426, 0.273, 0.573, 0.333])

We'll start by creating a canvas and drawing a large square that covers most of the canvas:

```
size(200, 200);
rect(0, 0, 180, 180);
```

![](bbox=[0.3, 0.46, 0.7, 0.65])

Next, we'll declare two variables to hold the pixel column and pixel row location that we will select at random for each of the little circles we will draw. We'll initialize these variables to zero.

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;
```