# Noncompliant Code Example

This noncompliant code example attempts to reduce a floating-point number to a denormalized value and then restore the value.

```
float x = 1/3.0f;
System.out.println("Original : " + x);
x = x * 7e-45f;
System.out.println("Denormalized: " + x);
x = x / 7e-45f;
System.out.println("Restored : " + x);
```

Because this operation is imprecise, this code produces the following output when run in FP-strict mode:

Original : 0.33333334
Denormalized: 2.8E-45
Restored : 0.4

# Compliant Solution

Do not use code that could use denormalized numbers. When calculations using float produce denormalized numbers, use of double can provide sufficient precision.

```
double x = 1/3.0;
System.out.println("Original : " + x);
x = x * 7e-45;
System.out.println("Denormalized: " + x);
x = x / 7e-45;
System.out.println("Restored : " + x);
```

This code produces the following output in FP-strict mode:

Original : 0.3333333333333333
Denormalized: 2.3333333333333333E-45
Restored : 0.3333333333333333

# Exceptions

NUM05-EX0: Denormalized numbers are acceptable when suitable numerical analysis demonstrates that the computed values meet all accuracy and behavioral requirements appropriate to the application.