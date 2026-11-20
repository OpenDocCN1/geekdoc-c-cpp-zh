# 17.7 IntStream Operations

[This section demonstrates how lambdas and streams can be used to simplify programming tasks like those you learned in Chapter 7, Arrays and ArrayLists.]

Figure 17.9 demonstrates additional IntStream operations on streams created from arrays. The IntStream techniques shown in this and the prior examples also apply to LongStreams and DoubleStreams for long and double values, respectively. We walk through the code in Sections 17.7.1–17.7.4.

```
// Fig. 17.9: IntStreamOperations.java
// Demonstrating IntStream operations.
import java.util.Arrays;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
public class IntStreamOperations {
public static void main(String args) {
int[] values = { 3, 10, 6, 1, 4, 8, 2, 5, 9, 7 };
// display original values
System.out.print("Original values: ");
System.out.print(values);
IntStream.of(values)
.mapToObj(Integer::valueOf)
.collect(Collectors.joining(" ")));
// count, min, max, sum and average of the values
System.out.printf("%n%nCount: %d%n", IntStream.of(values).count());
System.out.printf("Min: %d%n", IntStream.of(values).min().getAsInt());
System.out.printf("Max: %d%n", IntStream.of(values).max().getAsInt());
System.out.printf("Sum: %d%n", IntStream.of(values).sum());
System.out.printf("Average: %.2f%n", IntStream.of(values).average().getAsDouble());
// sum of values with reduce method
System.out.printf("%nSum via reduce method: %d%n",
IntStream.of(values)
.reduce(0, (x, y) -> x + y));
// product of values with reduce method
System.out.printf("Product via reduce method: %d%n",
IntStream.of(values)
.reduce((x, y) -> x * y).getAsInt());
// sum of squares of values with map and sum methods
System.out.printf("%nSum of squares of values via map and sum: %d%n%n",
IntStream.of(values)
.map(x -> x * x)
.sum());
}
```