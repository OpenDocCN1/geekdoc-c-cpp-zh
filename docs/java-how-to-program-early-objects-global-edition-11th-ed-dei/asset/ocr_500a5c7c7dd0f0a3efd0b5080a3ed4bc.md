+   - Both iteration and recursion involve iteration: Iteration explicitly uses an iteration statement, whereas recursion achieves iteration through repeated method calls.
+   - Iteration and recursion each involve a termination test: Iteration terminates when the loop-continuation condition fails, whereas recursion terminates when a base case is reached.
+   - Iteration with counter-controlled iteration and recursion both gradually approach termination: Iteration keeps modifying a counter until the counter assumes a value that makes the loop-continuation condition fail, whereas recursion keeps producing smaller versions of the original problem until the base case is reached.
+   - Both iteration and recursion can occur infinitely: An infinite loop occurs with iteration if the loop-continuation test never becomes false, whereas infinite recursion occurs if the recursion step does not reduce the problem each time in a manner that converges on the base case, or if the base case is not tested.

To illustrate the differences between iteration and recursion, let's examine an iterative solution to the factorial problem (Fig. 18.9, lines 10–12). Here we use an iteration statement, rather than a selection statement (Fig. 18.3, lines 7–12). Both solutions use a termination test. In the recursive solution (Fig. 18.3), line 7 tests for the base case. In Fig. 18.9's iterative solution, line 10 tests the loop-continuation condition—if the test fails, the loop terminates. Finally, instead of producing smaller versions of the original problem, the iterative solution uses a counter that is modified until the loop-continuation condition becomes false.

```
// Fig. 18.9: FactorialCalculator.java
// Iterative factorial method.

public class FactorialCalculator {
// iterative declaration of method factorial
public long factorial(long number) {
long result = 1;

// iteratively calculate factorial
for (long i = number; i >= 1; i--) {
result *= i;
}

return result;
}

public static void main(String[] args) {
// calculate the factorials of 0 through 10
for (int counter = 0; counter <= 10; counter++) {
System.out.printf("%d! = %d%n", counter, factorial(counter));
}
}
}
```

Fig. 18.9 | Iterative factorial method. (Part 1 of 2)