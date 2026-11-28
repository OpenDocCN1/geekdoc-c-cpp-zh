# Noncompliant Code Example

This noncompliant code example uses a floating-point variable as a loop counter. The decimal number 0.1 cannot be precisely represented as a `float` or even as a `double`.

```
for (float x = 0.1f; x <= 1.0f; x += 0.1f) {
    System.out.println(x);
}
```

Because 0.1f is rounded to the nearest value that can be represented in the value set of the `float` type, the actual quantity added to `x` on each iteration is somewhat larger than 0.1. Consequently, the loop executes only nine times and typically fails to produce the expected output.

# Compliant Solution

This compliant solution uses an integer loop counter from which the desired floating-point value is derived.

```
for (int count = 1; count <= 10; count += 1) {
    float x = count/10.0f;
    System.out.println(x);
}
```

# Noncompliant Code Example

This noncompliant code example uses a floating-point loop counter that is incremented by an amount that is typically too small to change its value given the precision.

```
for (float x = 10000001.0f; x <= 10000010.0f; x += 1.0f) {
    /* ... */
}
```

The code loops forever on execution.

# Compliant Solution

This compliant solution uses an integer loop counter from which the floating-point value is derived. Additionally, it uses a `double` to ensure that the available precision suffices to represent the desired values. The solution also runs in FP-strict mode to guarantee portability of its results. See NUM06-J for more information.