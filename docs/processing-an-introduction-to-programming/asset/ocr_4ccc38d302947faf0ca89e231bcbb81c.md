```
for (int count = 0; count < temperatures.length; count = count + 1)
{
    fill(255, 0, 0); // red
}
```

Next, we need to draw the rectangle. For this, we will need to know the pixel row location of the rectangle's upper-left corner. This depends on which bar we are drawing, so we'll need to calculate this row position. We know that the space between the bars is 35 pixels:

![](bbox=[0.31, 0.24, 0.67, 0.43])

Thus, as our loop counter variable counts from 0 to 5, we can describe the pixel row position of each bar as

```
(count + 1) * 35
```

However, because we stored this value in our spaceBetween variable, we can instead write our expression as

```
(count + 1) * spaceBetween
```

As we count through our for loop, this expression will calculate the correct pixel row number using each value of count, from 0 to 5. We declared the variable barTop so that we can store this calculated pixel row position. Thus, we can assign the result of the above expression to this variable with the following statement:

```
for (int count = 0; count < temperatures.length; count = count + 1)
{
    fill(255, 0, 0); // red
    barTop = (count + 1) * spaceBetween;
}
```

We are now ready to call the rect() function. The first argument needed for this function is the pixel column position of the upper-left corner of the rectangle. For each of the bars, this will always be at column 0, the left edge of the canvas. Thus, we start our call to the rect() function with