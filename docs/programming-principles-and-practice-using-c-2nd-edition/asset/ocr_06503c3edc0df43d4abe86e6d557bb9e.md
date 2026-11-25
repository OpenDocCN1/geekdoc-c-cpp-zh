```
Function s (one,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s1 (slope,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s2 (square,r_min,r_max,orig,n_points,x_scale,y_scale);
```

```
win.attach(s);
win.attach(s2);
win.attach(s3);
win.wait_for_button();
```

First, we define a bunch of constants so that we won't have to litter our code with “magic constants.” Then, we make a window, define the functions, attach them to the window, and finally give control to the graphics system to do the actual drawing.

All of this is repetition and “boilerplate” except for the definitions of the three Functions, s, s2, and s3:

```
Function s (one,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s2 (slope,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s3 (square,r_min,r_max,orig,n_points,x_scale,y_scale);
```

Each `Graph_lib` specifies how its first argument (a function of one `double` argument returning a `double`) is to be drawn in a window. The second and third arguments give the range of x (the argument to the function to be graphed). The fourth argument (here, orig) tells the `function` where the origin (0,0) is to be located within the window.

If you think that the many arguments are confusing, we agree. Our ideal is to have as few arguments as possible, because having many arguments confuses and provides opportunities for bugs. However, here we need them. We’ll explain the last three arguments later (§15.3). First, however, let’s label our graphs:

![](bbox=[0.18, 0.61, 0.77, 0.93])