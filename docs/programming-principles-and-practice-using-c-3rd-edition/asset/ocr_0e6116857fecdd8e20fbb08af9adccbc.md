![](bbox=[0.205, 0.112, 0.75, 0.432])

The code is

```
Function s4 (dcos.r_min,r_max.orig,400,30,30);
s4.set_color(Color::blue);

Function s5 (sloping_cos,r_min,r_max.orig,400,30,30);
s5.set_color(Color::green);

x.label.move(-160,0);
x.notches.set_color(Color::dark_red);
```

In addition to adding those two functions, we also moved the x axis's label and (just to show how) slightly changed the color of its notches.

Finally, we graph a log, an exponential, a sine, and a cosine:

```
Function f1 (dlog,0.000001,r_max.orig,200,30,30); // log() logarithm, base e
Function f2 (dsin,r_min,r_max.orig,200,30,30); // sin()
f2.set_color(Color::blue);

Function f3 (dcos,r_min,r_max.orig,200,30,30); // cos()
Function f4 (dexp,r_min,r_max.orig,200,30,30); // exp() exponential e^x
```

Since log(0) is undefined (mathematically, minus infinity), we started the range for log at a small positive number.

This is messy and only an example of what we can do, rather than a recommendation of style.

Rather than labeling those functions we used color.

The result is