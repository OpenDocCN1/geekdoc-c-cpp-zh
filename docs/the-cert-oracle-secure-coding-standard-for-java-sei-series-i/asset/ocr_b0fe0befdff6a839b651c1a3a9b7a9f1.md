```
class Example {
  double d = 0.0;

  public void example() {
    float f = Float.MAX_VALUE;
    float g = Float.MAX_VALUE;
    this.d = f * g;
    System.out.println("d (" + this.d + ") might not be equal to " +
        (f * g));
  }

  public static void main(String[] args) {
    Example ex = new Example();
    ex.example();
  }
}
```

Magnitude loss would also occur if the value were stored to memory—for example, to a field of type float.

# Compliant Solution

This compliant solution uses the strictfp keyword to require exact conformance with standard Java floating point. Consequently, the intermediate value of both computations of f * g is identical to the value stored in this.d, even on platforms that support extended range exponents.

```
strictfp class Example {
  double d = 0.0;

  public void example() {
    float f = Float.MAX_VALUE;
    float g = Float.MAX_VALUE;
    this.d = f * g;
    System.out.println("d (" + this.d + ") might not be equal to " +
        (f * g));
  }

  public static void main(String[] args) {
    Example ex = new Example();
    ex.example();
  }
}
```