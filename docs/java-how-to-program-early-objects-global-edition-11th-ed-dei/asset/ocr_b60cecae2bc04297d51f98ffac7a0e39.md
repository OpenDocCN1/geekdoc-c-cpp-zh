as int, because that's what an IntPredicate requires. We generally let the compiler infer the lambda parameter's type in our examples.

# Scope and Lambdas

Unlike methods, lambdas do not have their own scope. So, for example, you cannot shadow an enclosing method's local variables with lambda parameters that have the same names. A compilation error occurs in this case, because the method's local variables and the lambda parameters are in the same scope.

# Capturing Lambdas and Final Local Variables

A lambda that refers to a variable from the enclosing method (known as the lambda's lexical scope) is a capturing lambda. For such a lambda, the compiler captures the local variable's value and stores it with the lambda to ensure that the lambda can use the value when the lambda eventually executes. This is important, because you can pass a lambda to another method that executes the lambda after its lexical scope no longer exists.

Any local variable that a lambda refers to in its lexical scope must be final. Such a variable either can be explicitly declared final or it can be effectively final (Java SE 8). For an effectively final variable, the compiler infers that the local variable could have been declared final, because its enclosing method never modifies the variable after it's declared and initialized.

# 17.10 Stream<Integer> Manipulations

[This section requires the interface concepts introduced in Sections 10.9–10.10.]

So far, we've processed IntStreams. A Stream performs tasks on reference-type objects. IntStream is simply an int-optimized Stream that provides methods for common int operations. Figure 17.11 performs filtering and sorting on a Stream<Integer>, using techniques similar to those in prior examples, and shows how to place a stream pipeline's results into a new collection for subsequent processing. We'll work with Streams of other reference types in subsequent examples.

```
```java
// Fig. 17.11: ArraysAndStreams.java
// Demonstrating lambdas and streams with an array of Integers.
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class ArraysAndStreams {
   public static void main(String[] args) {
      Integer[] values = {2, 9, 5, 0, 3, 7, 1, 4, 8, 6};

      // display original values
      System.out.printf("Original values: %s%n", Arrays.asList(values));
```
```