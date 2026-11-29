# C++

The C++ Standard specifies no such requirement.

# Common Implementations

When translating programs for use with a symbolic debugger, most implementations tend to closely follow the requirements of the abstract machine. This ensures that the values of objects, in memory, closely follow their evaluations in the source code. This simplifies things considerably for developers, who might be having enough trouble following the behavior of a program, and don’t need the additional confusion of objects receiving values at different times to those specified in the source.

This seemingly innocuous requirement prohibits implementations from performing expression rewriting.

# Coding Guidelines

Trying to second-guess how an implementation might process a given construct is generally a fruitless exercise. Assuming that an implementation behaves like the abstract machine is a useful starting point that does not often need to be improved on.

# Example

In the following an implementation may spot that the subexpression x*y occurs in two places and the values of x and y are not modified between these two points. The extent to which this information can be used will depend on the number of registers available for holding temporary values, the relative cost of evaluating x*y, and the priority given to this optimization opportunity relative to other opportunities within the function f.

```
extern int x, y;

void f(void)
{
    int a,
        b;

    a = x * y;
    /*
     * Code that does not change the values of x and y.
     */
    b = x * y;
}
```

An actual implementation need not evaluate part of an expression if it can deduce that its value is not used and that no needed side effects are produced (including any caused by calling a function or accessing a volatile object).

# Commentary

This statement forms part of the as-if rule.

In the following the value is used, but it is also known at translation time. To answer the question of whether there are any needed side effects requires varying degrees of source analysis sophistication:

```
extern int g(void);
extern int glob;

void f(void)
{
    int loc;

    loc = 0 * g();    /* Result always zero, but could have needed side effect. */
    loc = 0 * (glob + 4); /* Result always zero, no side effects. */
}
```