Thus, make sure that the arguments in your call to the `size()` function appear in the correct order:

```
size(150, 200);
```

Select File > Save to resave the current program. We will continue working with this program in the next section.

# Drawing Points: The point() Function

We can draw a “point” at a specific pixel location using the point() function. For example, let’s add the following statement to our program:

```
size(150, 200);
point(75, 100);
```

When we run our program and look carefully, we see a single black pixel near the center of our canvas:

![](bbox=[0.423, 0.392, 0.577, 0.533])

As we have seen, by default, Processing draws a point on the canvas as a single black pixel. Why was the point draw at this particular canvas location? Because the first argument we supply to the point() function

```
point(75, 100);
```

specifies the pixel column where the point is to be located. The second argument we supply to the point() function

```
point(75, 100);
```

specifies the pixel row where the point is to be located.

![](bbox=[0.353, 0.733, 0.647, 0.933])