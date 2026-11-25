And when that call of primary() returns to term(), we get back to

![](bbox=[0.15, 0.13, 0.65, 0.3])

And so on. The stack, also called the _call stack_, is a data structure that grows and shrinks at one end according to the rule “Last in, first out.”

Please remember that the details of how a call stack is implemented and used vary from C++ implementation to C++ implementation, but the basics are as outlined here. Do you need to know how function calls are implemented to use them? Of course not! You have done well enough before this implementation subsection, but many programmers like to know and many use phrases like “activation record” and “call stack,” so it’s better to know what they mean.

# 7.4.9 Compile-time computation

A function represents a calculation, and sometimes we want to do a calculation at compile time. The reason to want a calculation to be evaluated by the compiler is usually to avoid having the same calculation done millions of times at run time. We use functions to make our calculations comprehensible, so naturally we sometimes want to use a function in a constant expression. We convey our intent to have a function evaluated by the compiler by declaring the function constexpr (§3.3.1). A constexpr function can be evaluated by the compiler if it is given constant expressions as arguments. For example:

```
constexpr double xscale = 10; // scaling factors
constexpr double yscale = 0.8;
```

```
constexpr Point scale(Point p) { return Point{xscale*p.x, yscale*p.y}; };
```

Assume that Point is a simple struct with members x and y representing 2D coordinates. Now, when we give scale() a Point argument, it returns a Point with coordinates scaled according to the factors xscale and yscale. For example:

```
void user(int x, int y)
{
    Point p1 (x,y); // at compile time, we don’t know the value of p1
    constexpr Point p2 {10,10};
    Point p3 = scale(p1); // OK: p3 == (100,8); run-time evaluation is fine
    constexpr Point p4 = scale(p2); // OK: p4 == (100,8); scale(p2) is a constant
}
```