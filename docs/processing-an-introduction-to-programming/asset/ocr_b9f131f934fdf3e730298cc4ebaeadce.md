the fill color. We will learn later in this chapter how to change both the stroke color and fill color.

There is not a function in Processing for drawing a *square*. However, we can easily draw a square using the `rect()` function if we simply specify the rectangle's width and height to be the same number of pixels:

```
size(150, 200);
rect(50, 60, 80, 80);
```

![](bbox=[0.4, 0.26, 0.6, 0.41])

Select File > Save to resave this program. We will continue working with it in the next section.

# Drawing Ellipses: The ellipse() Function

Processing also makes it easy for us to draw ellipses using the `ellipse()` function. For example, let's change the second statement in our program to the following:

```
size(150, 200);
ellipse(50, 60, 90, 75);
```

Now, when we run our program, Processing draws the following:

![](bbox=[0.4, 0.67, 0.6, 0.82])

We see this particular ellipse because the *first* and *second* arguments we supply to the `ellipse()` function

```
ellipse(50, 60, 90, 75);
```