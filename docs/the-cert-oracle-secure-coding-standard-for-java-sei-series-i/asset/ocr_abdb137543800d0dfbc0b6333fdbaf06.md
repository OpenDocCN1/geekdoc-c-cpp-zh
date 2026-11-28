```
public class DivideException {
  public static void division(int totalSum, int totalNumber)
      throws ArithmeticException, IOException {
    int average = totalSum / totalNumber;
    // Additional operations that may throw IOException...
    System.out.println("Average: " + average);
  }
}

public static void main(String[] args) {
  try {
    division(200, 5);
    division(200, 0); // Divide by zero
  } catch (Exception e) {
    System.out.println("Divide by zero exception : "
        + e.getMessage());
  }
}
```

# Noncompliant Code Example

This noncompliant code example attempts to solve the problem by specifically catching ArithmeticException. However, it continues to catch Exception and consequently catches both unanticipated checked exceptions and unanticipated runtime exceptions.

```
try {
  division(200, 5);
  division(200, 0); // Divide by zero
} catch (ArithmeticException ae) {
  throw new DivideByZeroException();
} catch (Exception e) {
  System.out.println("Exception occurred : " + e.getMessage());
}
```

Note that DivideByZeroException is a custom exception type that extends Exception.

# Compliant Solution

This compliant solution catches only the specific anticipated exceptions (ArithmeticException and IOException). All other exceptions are permitted to propagate up the call stack.