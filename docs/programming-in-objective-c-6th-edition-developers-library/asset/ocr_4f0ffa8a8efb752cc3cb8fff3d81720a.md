If you define your `Square` this way, it becomes responsible for allocating the memory for the rectangle it contains. For example, without overriding methods, the statement

![](bbox=[0.05, 0.05, 0.25, 0.07])

```
Square *mySquare = [[Square alloc] init];
```

allocates a new `Square` object but does not allocate a `Rectangle` object stored in its instance variable, `rect`.

A solution is to override `init` or add a new method such as `initWithSide:` to do the allocation. That method can allocate the `Rectangle rect` and set its side appropriately.

When defining your methods in your `Square` class, you can still take advantage of the `Rectangle`'s methods. For example, here's how you could implement the `area` method:

```
- (int) area
{
    return [rect area];
}
```

Implementing the remaining methods is left as an exercise for you (see Exercise 5, which follows).

# Exercises

+   1. Extend the `MathOps` category from Program 11.1 to also include an `invert` method, which returns a `Fraction` that is an inversion of the receiver.

+   2. Add a category to the `Fraction` class called `Comparison`. In this category, add two methods according to these declarations:

![](bbox=[0.05, 0.5, 0.25, 0.52])

```
- (BOOL) isEqualTo: (Fraction *) f;
- (int) compare: (Fraction *) f;
```

The first method should return YES if the two fractions are identical and should return NO otherwise. Be careful about comparing fractions. (For example, comparing 3/4 to 6/8 should return YES.)

The second method should return -1 if the receiver compares less than the fraction represented by the argument, return 0 if the two are equal, and return 1 if the receiver is greater than the argument.

+   3. Extend the `Fraction` class by adding methods that conform to the informal protocol `NSComparisonMethods`, as listed earlier in this chapter. Implement the first six methods from that protocol (`isEqualTo:`, `isLessThanOrEqualTo:`, `isLessThan:`, `isGreaterThanOrEqualTo:`, `isGreaterThan:`, `isNotEqualTo:`) and test them.

+   4. The functions `sin()`, `cos()`, and `tan()` are part of the C Standard Library (as `scanf()` is). These functions are declared in the system header file `math.h`, which is automatically imported into your program when you import `Foundation.h`.

You can use these functions to calculate the sine, cosine, or tangent, respectively, of their `double` argument, which is expressed in radians. The result is also returned as a double precision floating-point value. So, you can use this line to calculate the sine of `d`, with the angle `d` expressed in radians: