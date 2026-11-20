creates a Stream<Integer>, filters the stream to locate all the values greater than 4 and collects the results into a List<Integer>. Stream method filter's lambda argument implements the functional interface Predicate (package java.util.function), which represents a one-parameter method that returns a boolean indicating whether the parameter value satisfies the predicate.

We assign the stream pipeline's resulting List<Integer> to variable greaterThan4, which is used in line 25 to display the values greater than 4 and used again in lines 37–39 to perform additional operations on only the values greater than 4.

# 17.10.4 Filtering and Sorting a Stream and Collecting the Results

The stream pipeline in lines 29–32

```
Arrays.stream(values)
	.filter(value -> value > 4)
	.sorted()
	.collect(Collectors.toList())
```

displays the values greater than 4 in sorted order. First, line 29 creates a Stream<Integer>. Then line 30 filters the elements to locate all the values greater than 4. Next, line 31 indicates that we'd like the results sorted. Finally, line 32 collects the results into a List<Integer>, which is then displayed as a String.

> Performance Tip 17.2 Call filter before sorted so that the stream pipeline sorts only the elements that will be in the stream pipeline's result.

# 17.10.5 Sorting Previously Collected Results

The stream pipeline in lines 37–39

```
greaterThan4.stream()
	.sorted()
	.collect(Collectors.toList()));
```

uses the greaterThan4 collection created in lines 21–24 to show additional processing on the results of a prior stream pipeline. List method stream creates the stream. Then we sort the elements and collect the results into a new List<Integer> and display its String representation.

# 17.11 Stream<String> Manipulations

> [This section demonstrates how lambdas and streams can be used to simplify programming tasks that you learned in Chapter 14, Strings, Characters and Regular Expressions.]

So far, we've manipulated only streams of int values and Integer objects. Figure 17.12 performs similar stream operations on a Stream<String>. In addition, we demonstrate case-insensitive sorting and sorting in descending order. Throughout this example, we use the String array strings (lines 9–10) that's initialized with color names—some with an initial uppercase letter. Line 13 displays the contents of strings before we perform any stream processing. We walk through the rest of the code in Sections 17.11.1–17.11.3.