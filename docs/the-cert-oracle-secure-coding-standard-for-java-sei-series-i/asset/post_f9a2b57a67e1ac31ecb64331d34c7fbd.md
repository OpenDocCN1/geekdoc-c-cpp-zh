
Because this unordered property is often unexpected, direct comparisons with NaN must not be performed. Problems can arise when programmers write code that compares floating-point values without considering the semantics of NaN. For example, input validation checks that fail to consider the possibility of a NaN value as input can produce unexpected results. See rule NUM08-J for additional information.

### Noncompliant Code Example

This noncompliant code example attempts a direct comparison with NaN. In accordance with the semantics of NaN, all comparisons with NaN yield false (with the exception of the != operator, which returns true). Consequently, this comparison always returns false, and the "result is NaN" message is never printed.

```java
public class NaNComparison {
    public static void main(String[] args) {
        double x = 0.0;
        double result = Math.cos(1/x); // returns NaN if input is infinity
        if (result == Double.NaN) { // comparison is always false!
            System.out.println("result is NaN");
        }
    }
}
```

### Compliant Solution

This compliant solution uses the method Double.isNaN() to check whether the expression corresponds to a NaN value.

```java
public class NaNComparison {
    public static void main(String[] args) {
        double x = 0.0;
        double result = Math.cos(1/x); // returns NaN when input is infinity
        if (Double.isNaN(result)) {
            System.out.println("result is NaN");
        }
    }
}
```

### Risk Assessment

Comparisons with NaN values can lead to unexpected results.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| NUM07-J | low | probable | medium | P4 | L3 |

### Automated Detection

Automated detection of floating-point comparison operators is straightforward. Sound determination of whether the possibility of an unordered result has been correctly handled is not feasible in the general case. Heuristic checks could be useful.

### Bibliography

- [FindBugs 2008] FE: Doomed test for equality to NaN
- [JLS 2005] §4.2.3, Floating-Point Types, Formats, and Values

## NUM08-J. Check floating-point inputs for exceptional values

Floating-point numbers can take on three exceptional values: infinity, -infinity, and NaN (not-a-number). These values are produced as a result of exceptional or otherwise unresolvable floating-point operations, such as division by zero. These exceptional values can also be obtained directly from user input through methods such as Double.valueOf(String s). Failure to detect and handle such exceptional values can result in inconsistent behavior.

The method Double.valueOf(String s) can return NaN or an infinite double, as specified by its contract. Programs must ensure that all floating-point inputs (especially those obtained from the user) are free of unexpected exceptional values. The methods Double.isNaN(double d) and Double.isInfinite(double d) can be used for this purpose.

NaN values are particularly problematic because they are unordered. That is, the expression NaN == NaN always returns False. See rule NUM07-J for more information.

### Noncompliant Code Example

This noncompliant code example accepts user data without validating it.

```java
double currentBalance; // User's cash balance
void doDeposit(String userInput) {
  double val;
  try {
    val = Double.valueOf(userInput);
  } catch (NumberFormatException e) {
    // Handle input format error
  }
  if (val >= Double.MAX_VALUE - currentBalance) {
      // Handle range error
  }
  currentBalance += val;
}
```

This code will produce unexpected results when an exceptional value is entered for val and subsequently used in calculations or as control values. The user could, for example, input the strings infinity or NaN on the command line, which would be parsed by Double.valueOf(String s) into the floating-point representations of either infinity or NaN. All subsequent calculations using these values would be invalid, possibly causing runtime exceptions or enabling DoS attacks.

In this noncompliant code example, entering NaN for val would cause currentBalance to be set to NaN, corrupting its value. If this value were used in other expressions, every resulting value would also become NaN, possibly corrupting important data.

### Compliant Solution

This compliant solution validates the floating-point input before using it. The value is tested to ensure that it is neither infinity, -infinity, nor NaN.

```java
double currentBalance; // User's cash balance

void doDeposit(String s){
    double val;
    try {
        val = Double.valueOf(userInput);
    } catch (NumberFormatException e) {
        // Handle number format error
    }
    if (Double.isInfinite(val)){
        // Handle infinity error
    }
    if (Double.isNaN(val)) {
        // Handle NaN error
    }
    if (val >= Double.MAX_VALUE - currentBalance) {
        // Handle range error
    }
    currentBalance += val;
}
```

### Exceptions

NUM08-EX0: Occasionally, NaN, infinity, or -infinity may be acceptable as expected inputs to a program. In such cases, explicit checks might not be necessary. However, such programs must be prepared to handle these exceptional values gracefully and should prevent propagation of the exceptional values to other code that fails to handle exceptional values. The choice to permit input of exceptional values during ordinary operation should be explicitly documented.

### Risk Assessment

Incorrect or missing validation of floating-point input can result in miscalculations and unexpected results, possibly leading to inconsistent program behavior and denial of service.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| NUM08-J | low | probable | medium | P4 | L3 |

### Automated Detection

Automated detection is infeasible in the general case. It could be possible to develop a taint-like analysis that detects many interesting cases.

### Related Guidelines

- The CERT C Secure Coding Standard FLP04-C. Check floating point inputs for exceptional values
- The CERT C++ Secure Coding Standard FLP04-CPP. Check floating point inputs for exceptional values

### Bibliography

- [IEEE 754]
- [IEEE 1003.1, 2004]

## NUM09-J. Do not use floating-point variables as loop counters

Floating-point variables must not be used as loop counters. Limited-precision IEEE 754 floating-point types cannot represent

- all simple fractions exactly.
- all decimals precisely, even when the decimals can be represented in a small number of digits.
- all digits of large values, meaning that incrementing a large floating-point value might not change that value within the available precision.

### Noncompliant Code Example

This noncompliant code example uses a floating-point variable as a loop counter. The decimal number 0.1 cannot be precisely represented as a `float` or even as a `double`.

```java
for (float x = 0.1f; x <= 1.0f; x += 0.1f) {
    System.out.println(x);
}
```

Because 0.1f is rounded to the nearest value that can be represented in the value set of the `float` type, the actual quantity added to `x` on each iteration is somewhat larger than 0.1. Consequently, the loop executes only nine times and typically fails to produce the expected output.

### Compliant Solution

This compliant solution uses an integer loop counter from which the desired floating-point value is derived.

```java
for (int count = 1; count <= 10; count += 1) {
    float x = count/10.0f;
    System.out.println(x);
}
```

### Noncompliant Code Example

This noncompliant code example uses a floating-point loop counter that is incremented by an amount that is typically too small to change its value given the precision.

```java
for (float x = 10000001.0f; x <= 10000010.0f; x += 1.0f) {
    /* ... */
}
```

The code loops forever on execution.

### Compliant Solution

This compliant solution uses an integer loop counter from which the floating-point value is derived. Additionally, it uses a `double` to ensure that the available precision suffices to represent the desired values. The solution also runs in FP-strict mode to guarantee portability of its results. See NUM06-J for more information.
