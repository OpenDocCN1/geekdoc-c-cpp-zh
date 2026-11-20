```
// displaying the elements in sorted order
System.out.printf("%nValues displayed in sorted order: %s%n",
IntStream.of(values)
.sorted()
.mapToObj(String::valueOf)
.collect(Collectors.joining(" ")));
```

```
Original values: 3 10 6 1 4 8 2 5 9 7
Count: 10
Min: 1
Max: 10
Sum: 55
Average: 5.50

Sum via reduce method: 55
Product via reduce method: 3628800
Sum of squares via map and sum: 385
Values displayed in sorted order: 1 2 3 4 5 6 7 8 9 10
```

Fig. 17.9 | Demonstrating IntStream operations. (Part 2 of 2).

# ## 17.7.1 Creating an IntStream and Displaying Its Values

IntStream static method of (line 14) receives an int array argument and returns an IntStream for processing the array's values. The stream pipeline in lines 14–16

```
IntStream.of(values)
.mapToObj(String::valueOf)
.collect(Collectors.joining(" ")));
```

displays the stream's elements. First, line 14 creates an IntStream for the values array, then lines 15–16 use the mapToObj and collect methods as shown Fig. 17.8 to obtain a String representation of the stream's elements separated by spaces. We use this technique several times in this example and subsequent examples to display stream elements.

This example repeatedly creates an IntStream from the array values using:

```
IntStream.of(values)
```

You might think that we could simply store the stream and reuse it. However, once a stream pipeline is processed with a terminal operation, the stream cannot be reused, because it does not maintain a copy of the original data source.

# ## 17.7.2 Terminal Operations count, min, max, sum and average

Class IntStream provides various terminal operations for common stream reductions on streams of int values:

+   - count (line 19) returns the number of elements in the stream.
+   - min (line 21) returns an OptionalInt (package java.util) possibly containing the smallest int in the stream. For any stream, it's possible that there are no ele-