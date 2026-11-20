# Table 6-1 (continued)

| Terminal and Aggregate Methods | Explanation |
| :--- | :--- |
| `void forEachOrdered(Consumer<? super T> action)` | Executes the action against each element of the input stream, ensuring that the elements of the input stream are processed in order. |
| `long count()` | Returns the number of elements in the stream. |
| `Optional<T> max(Comparator<? super T> comparator)` | Returns the largest element in the stream. |
| `Optional<T> min(Comparator<? super T> comparator)` | Returns the smallest element in the stream. |
| `OptionalDouble average()` | Returns the average value of the elements in the stream. Valid only for DoubleStream, IntStream, and LongStream. |
| `resultType sum()` | Returns the sum of the elements in the stream. Result type is double for DoubleStream, int for IntStream, and long for LongStream |
| `resultType summaryStatistics()` | Returns a summary statistics object that includes property methods named getCount, getSum, getAverage, getMax, and getMin of the elements in the stream. The result type is IntSummaryStatistics for an IntStream, DoubleSummaryStatistics for a DoubleStream, and LongSummaryStatistics for a LongStream. |

The first group of methods in Table 6-1 define methods that return other Stream objects. Each of these methods manipulates the stream in some way, then passes the altered stream down the pipeline to be processed by another operation.

The filter method is one of the most commonly used stream methods. It’s argument, called a predicate, is a function that returns a boolean value. The function is called once for every element in the stream and is passed a single argument that contains the element under question. If the method returns