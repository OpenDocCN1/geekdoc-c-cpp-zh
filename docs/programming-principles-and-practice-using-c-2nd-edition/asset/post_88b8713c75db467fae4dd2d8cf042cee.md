
Function(Fct f, double r1, double r2, Point orig,
         int count = 100, double xscale = 25, double yscale = 25);
};

Function is a Shape with a constructor that generates a lot of line segments and
stores them in its Shape part. Those line segments approximate the values of
function f. The values of f are calculated count times for values equally spaced in
the [r1:r2) range:

```
Function::Function(Fct f, double r1, double r2, Point xy,
                   int count, double xscale, double yscale)
  // graph f(x) for x in [r1:r2) using count line segments with (0,0) displayed at xy
  // x coordinates are scaled by xscale and y coordinates scaled by yscale
  {
    if (r2-r1<=0) error("bad graphing range");
    if (count<=0) error("non-positive graphing count");
    double dist = (r2-r1)/count;
    double r = r1;
    for (int i = 0; i<count; ++i) {
      add(Point(xy.x+int(r*xscale),xy.y-int(f(r)*yscale)));
      r += dist;
    }
  }
```

The xscale and yscale values are used to scale the x coordinates and the y coordinates, respectively. We typically need to scale our values to make them fit appropriately into a drawing area of a window.

Note that a Function object doesn't store the values given to its constructor,
so we can't later ask a function where its origin is, redraw it with different scaling,
etc. All it does is to store points (in its Shape) and draw itself on the screen. If we
wanted the flexibility to change a Function after construction, we would have to
store the values we wanted to change (see exercise 2).

What is the type Fct that we used to represent a function argument? It is a
variant of a standard library type called std::function that can "remember" a
function to be called later. Fct requires its argument to be a double and its return
type to be a double.

### 15.3.1 Default Arguments

Note the way the Function constructor arguments xscale and yscale were given
initializers in the declaration. Such initializers are called default arguments, and their
values are used if a caller doesn't supply values. For example:

```
Function s1 (one, r_min, r_max, orig, n_points, x_scale, y_scale);
Function s2 (slope, r_min, r_max, orig, n_points, x_scale);    // no yscale
Function s3 (square, r_min, r_max, orig, n_points); // no xscale, no yscale
Function s4 (sqrt, r_min, r_max, orig); // no count, no xscale, no yscale
```

This is equivalent to

```
Function s1 (one, r_min, r_max, orig, n_points, x_scale, y_scale);
Function s2 (slope, r_min, r_max, orig, n_points, x_scale, 25);
Function s3 (square, r_min, r_max, orig, n_points, 25, 25);
Function s4 (sqrt, r_min, r_max, orig, 100, 25, 25);
```

Default arguments are used as an alternative to providing several overloaded functions. Instead of defining one constructor with three default arguments, we could have defined four constructors:

```
struct Function : Shape { // alternative, not using default arguments
Function(Fct f, double r1, double r2, Point orig,
int count, double xscale, double yscale);
// default scale of y:
Function(Fct f, double r1, double r2, Point orig,
int count, double xscale);
// default scale of x and y:
Function(Fct f, double r1, double r2, Point orig, int count);
// default count and default scale of x or y:
Function(Fct f, double r1, double r2, Point orig);
```

It would have been more work to define four constructors, and with the four-constructor version, the nature of the default is hidden in the constructor definitions rather than being obvious from the declaration. Default arguments are frequently used for constructors but can be useful for all kinds of functions. You can only define default arguments for trailing parameters. For example:

```
struct Function : Shape {
Function(Fct f, double r1, double r2, Point orig,
int count = 100, double xscale, double yscale); // error
}
```

If a parameter has a default argument, all subsequent parameters must also have one:

```
struct Function : Shape {
Function(Fct f, double r1, double r2, Point orig,
int count = 100, double xscale=25, double yscale=25);
}
```

Sometimes, picking good default arguments is easy. Examples of that are the default for string (the empty string) and the default for vector (the empty vector). In other cases, such as Function, choosing a default is less easy; we found the ones we used after a bit of experimentation and a failed attempt. Remember, you don't have to provide default arguments, and if you find it hard to provide one, just leave it to your user to specify that argument.

### 15.3.2 More examples

We added a couple more functions, a simple cosine (cos) from the standard library, and – just to show how we can compose functions – a sloping cosine that follows the x/2 slope:

```
double sloping_cos(double x) { return cos(x)+slope(x); }
```

Here is the result:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_560_0.png)

The code is

```
Function s4(cos,t_min,t_max,orig,400,30,30);
s4.set_color(Color::blue);
Function s5(sloping_cos,t_min,t_max,orig,400,30,30);
s5.set_color(Color::green);
x_label.move(-160,0);
x.notches.set_color(Color::dark_red);
```

In addition to adding those two functions, we also moved the x axis's label and (just to show how) slightly changed the color of its notches.

Finally, we graph a log, an exponential, a sine, and a cosine:

```
Function f1(log,0.000001,r_max,orig,200,30,30); // log10(x)/1000000 looks like x
Function f2(sin,r_min,r_max,orig,200,30,30); // sin(x)
f2.set_color(Color::blue);
Function f3(cos,r_min,r_max,orig,200,30,30); // cos(x)
Function f4(exp,r_min,r_max,orig,200,30,30); // e^x (exponential)
Function f5(exp,r_min,r_max,orig,200,30,30);
```

Since log(0) is undefined (mathematically, minus infinity), we started the range for log at a small positive number. The result is

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_561_0.png)

Rather than labeling those functions we used color.

Standard mathematical functions, such as cos(), sin(), and sqrt(), are declared in the standard library header <cmath>. See §24.8 and §B.9.2 for lists of the standard mathematical functions.

### 15.3.3 Lambda expressions

It can get tedious to define a function just to have it to pass as an argument to a Function. Consequently, C++ offers a notation for defining something that acts as a function in the argument position where it is needed. For example, we could define the sloping_cos shape like this:

```
Function f5([](double x) { return cos(x)+slope(x); },r_min,r_max,orig,400,30,30);
```

The [](double x) { return cos(x)+slope(x); } is a lambda expression; that is, it is an unnamed function defined right where it is needed as an argument. The [ ] is called a *lambda introducer*. After the lambda introducer, the lambda expression specifies what arguments are required (the argument list) and what actions are to be performed (the function body). The return type can be deduced from the lambda body. Here, the return type is `double` because that’s the type of `cos(x)+slope(x)`. Had we wanted to, we could have specified the return type explicitly:

```
Function s5([](double x) -> double { return cos(x)+slope(x); },r_min,r_max,orig,400,30,30);
```

Specifying the return type for a lambda expression is rarely necessary. The main reason for that is that lambda expressions should be kept simple to avoid becoming a source of errors and confusion. If a piece of code does something significant, it should be given a name and probably requires a comment to be comprehensible to people other than the original programmer. We recommend using named functions for anything that doesn’t easily fit on a line or two.
The lambda introducer can be used to give the lambda expression access to local variables; see §15.5. See also §21.4.3.

## 15.4 Axis

We use Axis wherever we present data (e.g., §15.6.4) because a graph without information that allows us to understand its scale is most often suspect. An Axis consists of a line, a number of “notches” on that line, and a text label. The Axis constructor computes the axis line and (optionally) the lines used as notches on that line:

```
struct Axis : Shape {
    enum Orientation { x, y, z };
    Axis(Orientation d, Point xy, int length,
         int number_of_notches=0, string label = "");
    void draw_lines() const override;
    void move(int dx, int dy) override;
    void set_color(Color c);
    Text label;
    Lines notches;
};
```
