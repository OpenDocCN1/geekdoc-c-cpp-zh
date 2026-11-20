the row was
0,0,0,1,1,2,2,2,2,2,1,1,0,0,0

then this method will return an array of those characters:

Click here to view code image

```
[0,0,0,1,1,2,2,2,2,2,1,1,0,0,0]
// a real array, not just a textual representation of one.
```

Finally, at the end we have the count of that array.

So what does that magical line of code do? It counts the number of characters in the first row of the first level so that we know how many balls to loop through.

The next line stores a temp ball so that we can reuse that variable when we loop through our level. It's good to store a ball we can reuse later.

The next line gets ballWidth by taking the number of balls per row and multiplying it by the width of one ball and multiplying that by the space between each ball.

When we loop through each ball, we need to add an initial padding to the balls to make the whole level centered. To get the center X padding, we can get the width of the whole scene and subtract the total width of all the balls. We then divide that by 2 (see Figure 11.4).

(Scene Width - Ball Area Width) / 2

![](bbox=[0.06, 0.5, 0.92, 0.89])

Figure 11.4 Getting the center X padding

For the ball area height and the padding Y, we do a very similar calculation, except for