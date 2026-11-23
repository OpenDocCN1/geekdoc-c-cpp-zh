Consider once again our current program:

```
rect(10, 15, 40, 70);
ellipse(65, 50, 55, 70);
```

![](bbox=[0.43, 0.19, 0.55, 0.26])

If we add the statement

```
rect(10, 15, 40, 70);
ellipse(65, 50, 55, 70);
strokeWeight(10);
```

then, when we run this program, we see the same result as before:

![](bbox=[0.43, 0.42, 0.55, 0.49])

There is no change to the drawing that Processing produces because our call to the strokeWeight() currently take place after the calls to the rect() and ellipse() functions. In other words, we are changing the stroke weight too late, after the rectangle and ellipse have already been drawn. Only a point, line segment, or shape edge drawn after a call to the strokeWeight() function will have this new stroke weight.

Let's reposition the call to the strokeWeight() function so that it is before the call to the ellipse() function but after the call to the rect() function:

```
rect(10, 15, 40, 70);
strokeWeight(10);
ellipse(65, 50, 55, 70);
```

Now, when we run our program, only the ellipse is drawn with this new stroke weight:

![](bbox=[0.43, 0.77, 0.55, 0.84])

On the other hand, if we position the call to the strokeWeight() function before both the call to the rect() function and the call to the ellipse() function,