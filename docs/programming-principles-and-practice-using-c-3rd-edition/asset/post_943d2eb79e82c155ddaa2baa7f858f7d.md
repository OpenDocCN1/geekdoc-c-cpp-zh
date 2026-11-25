
```
Function s1 (one_r,min_r,max_r,orig,n_points,x_scale,y_scale);
Function s2 (slope_r,min_r,max_r,orig,n_points,x_scale,y_scale);
Function s3 (square_r,min_r,max_r,orig,n_points,x_scale,y_scale);
```

Each Function specifies how its first argument (a function of one double argument returning a double) to be drawn in a window. The second and third arguments give the range of x (the argument to the function to be graphed): [r_min:r_max]. The fourth argument (here, orig) tells the Function where the origin (0,0) is to be located within the window.

If you think that the many arguments are confusing, we agree. Our ideal is to have as few arguments as possible, because having many arguments confuses and provides opportunities for bugs. However, here we need them. We’ll explain the last three arguments later (§13.3). First, however, let’s label our graphs:

![](img/6af7720f6819df1efc73b9c641320024_396_0.png)

We always try to make our graphs self-explanatory. People don’t always read the surrounding text and good diagrams get moved around, so that the surrounding text is “lost.” Anything we put in as part of the picture itself is most likely to be noticed and – if reasonable – most likely to help the reader understand what we are displaying. Here, we simply put a label on each graph. The code for “labeling” was three Text objects (§11.8):

```
Text ts (Point(100,y_orig-40),"one");
Text ts2 (Point(100,y_orig-orig/2-20),"0.5*x");
Text ts3 (Point(x_orig-100,20),"x*x");
win.set_label("Function graphing: label functions");
win.wait_for_button();
```

From now on in this chapter, we’ll omit the repetitive code for attaching shapes to the window, labeling the window, and waiting for the user to hit “Next.”

However, that picture is still not acceptable. We note that 0.5*x touches x*x at (0,0) and that one crosses 0.5*x at (2,1) but that's far too subtle; we need axes to give the reader an unmistakable clue about what's going on. The code for the axes was two Axis objects (§13.4):

```
constexpr int xlength = xmax-40; // make the axis a bit smaller than the window
constexpr int ylength = ymax-40;
```

```
Axis x {Axis::x,Point{20,y_orig}, xlength, xlength/x_scale, "one notch == 1"};
Axis y {Axis::y,Point{x_orig,20}, ylength, ylength/y_scale, "one notch == 1"};
```

Using xlength/x_scale as the number of notches ensures that a notch represents the values 1, 2, 3, etc. Having the axes cross at (0,0) is convenient. If you prefer them along the left and bottom edges as is conventional for the display of data (§13.6), you can of course do that instead.

To distinguish the axes from the data, we use color:

```
x.set_color(Color::red);
y.set_color(Color::red);
```

And we get

![](img/6af7720f6819df1efc73b9c641320024_397_0.png)

This is acceptable, though for aesthetic reasons, we'd probably want a bit of empty space at the top to match what we have at the bottom and sides. It might also be a better idea to push the label for the x axis further to the left. We left these blemishes so that we could mention them – there are always more aesthetic details that we can work on. One part of a programmer's art is to know when to stop and use the time saved on something better (such as learning new techniques or sleep). Remember: "The best is the enemy of the good."

## 13.3 Function

The Function graphics interface class is defined like this:

```
using Fct = std::function<double(double)>; // function taking a double argument and returning a double

struct Function : Open_polyline {
    Function(Fct f, double r1, double r2, Point orig, int count = 100, double xscale = 25, double yscale = 25);
};
```

Function is a Shape with a constructor that generates a lot of line segments and stores them in its Shape part. Those line segments approximate the values of function f. The values of f are calculated count times for values equally spaced in the [r1:r2] range:

```
Function::Function(Fct f, double r1, double r2, Point xy, int count, double xscale, double yscale)
// graph f(x) for x in [r1:r2] using count line segments with (0,0) displayed at xy
// x coordinates are scaled by xscale and y coordinates scaled by yscale
{
    if (r2-r1<=0) error("bad graphing range");
    if (count==0) error("non-positive graphing count");
    double dist = (r2-r1)/count;
    double r = r1;
    for (int i = 0; i<count; ++i) {
        add(Point{xy.x+round_to_int(r*xscale),xy.y-round_to_int(f(r)*yscale)});
        r += dist;
    }
}
```

The xscale and yscale values are used to scale the x coordinates and the y coordinates, respectively. We typically need to scale our values to make them fit appropriately into a drawing area of a window.

Note that a Function object doesn't store the values given to its constructors, so we can't later ask a function where its origin is, redraw it with different scaling, etc. All it does is to store points (in its Shape) and draw itself on the screen. If we wanted the flexibility to change a Function after construction, we would have to store the values we wanted to change (see exercise 2).

When trying to use Fct with one of the standard-library mathematical functions, say cos, we get an unpleasant surprise:

```
Function f3 {cos,min_r,max_r,orig,200,30,30}; // error: can't deduce type of argument "cos"
```

The problem is that the standard library offers several cosine functions called cos so the compiler can't know which one we wanted. There are several ways to resolve this problem, but the simplest is to define a function that specifically does cos for the type we want, here double:

```
double dcos(double d) { return cos(d); } // dcos() chooses cos(double)

// ...

Function f3 {dcos,min_r,max_r,orig,200,30,30};
```

### 13.3.1 Default Arguments

Note the way the Function constructor arguments xscale and yscale were given initializers in the declaration. Such initializers are called default arguments and their values are used if a caller doesn't supply values. For example:

```
Function s(one, r_min, r_max, orig, n_points, x_scale, y_scale);
Function s2(slope, r_min, r_max, orig, n_points, x_scale); // no yscale
Function s3(square, r_min, r_max, orig, n_points); // no xscale, no yscale
Function s4(dsort, r_min, r_max, orig); // no count, no xscale, no yscale
```

This is equivalent to

```
Function s(one, r_min, r_max, orig, n_points, x_scale, y_scale);
Function s2(slope, r_min, r_max, orig, n_points, x_scale, 25);
Function s3(square, r_min, r_max, orig, n_points, 25, 25);
Function s4(dsort, r_min, r_max, orig, 100, 25, 25);
```

Default arguments are used as an alternative to providing several overloaded functions. Instead of defining one constructor with three default arguments, we could have defined four constructors. That would have been more work, and with the four-constructor version, the nature of the default is hidden in the constructor definitions rather than being obvious from the declaration. Default arguments are frequently used for constructors but can be useful for all kinds of functions. You can only define default arguments for trailing parameters. For example:

```
Function(Fct f, double r1, double r2, Point orig,
int count = 100, double xscale, double yscale); // error
```

If a parameter has a default argument, all subsequent parameters must also have one:

```
Function(Fct f, double r1, double r2, Point orig,
int count = 100, double xscale=25, double yscale=25);
```

Sometimes, picking good default arguments is easy. Examples of that are the default for string (the empty string) and the default for vector (the empty vector). In other cases, such as Function, choosing a default is less easy: we found the ones we used after a bit of experimentation and a failed attempt. Remember, you don't have to provide default arguments, and if you find it hard to provide one, just leave it to your user to specify that argument.

### 13.3.2 More examples

We added a couple more functions, a simple cosine (cos) from the standard library, and – just to show how we can compose functions – a sloping cosine that follows the 0.5*x slope:

```
double sloping_cos(double x) { return cos(x)+slope(x); }
```

Here is the result:
