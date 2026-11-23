```
line(0, 0, 75, 100);
```

Now, when we run our program, we see the following:

![](bbox=[0.41, 0.15, 0.59, 0.3])

This particular line segment is drawn because the *first* and *second* arguments we supply to the `line()` function

```
line(0, 0, 75, 100);
```

specify the column and row, respectively, of the pixel location of one endpoint of the line segment:

![](bbox=[0.41, 0.45, 0.61, 0.63])

Likewise, the *third* and *fourth* arguments we supply to the `line()` function specify the column and row, respectively, of the pixel location of the *other* endpoint of the line segment:

![](bbox=[0.41, 0.73, 0.63, 0.92])