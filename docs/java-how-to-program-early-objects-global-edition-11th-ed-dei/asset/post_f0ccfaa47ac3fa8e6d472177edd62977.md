
| Interface | Description |
|---|---|
| Function<T,R> | Represents a one-parameter method that performs a task on the parameter and returns a result—possibly of a different type than the parameter. The lambda you passed to IntStream method mapToObj (Section 17.6) implemented interface IntFunction—an int-specialized version of function. Later sections present several more examples of Functions. |
| Predicate<T> | Represents a one-parameter method that returns a boolean result. Determines whether the parameter satisfies a condition. The lambda you passed to IntStream method filter (Section 17.4) implemented interface IntPredicate—an int-specialized version of Predicate. Later sections present several more examples of Predicates. |
| Supplier<T> | Represents a no-parameter method that returns a result. Often used to create a collection object in which a stream operation's results are placed. You'll see several examples of Suppliers starting in Section 17.13. |
| UnaryOperator<T> | Represents a one-parameter method that returns a result of the same type as its parameter. The lambdas you passed in Section 17.3 to IntStream method map implemented IntUnaryOperator—an int-specialized version of UnaryOperator. Later sections present several more examples of UnaryOperators. |

Fig. 17.10 | The six basic generic functional interfaces in package java.util.function.

## 17.9 Lambdas: A Deeper Look

### Type Inference and a Lambda's Target Type

Lambda expressions can be used anywhere functional interfaces are expected. The Java compiler can usually _infer_ the types of a lambda's parameters and the type returned by a lambda from the context in which the lambda is used. This is determined by the lambda's target type—the functional-interface type that's expected where the lambda appears in the code. For example, in the call to IntStream method map from stream pipeline in Fig. 17.4

```java
IntStream.rangeClosed(1, 10)
        .map((int x) -> {return x * 2;})
        .sum()
```

the target type is IntUnaryOperator, which represents a method that takes one int parameter and returns an int result. In this case, the lambda parameter's type is explicitly declared to be int and the compiler _infers_ the lambda's return type as int, because that's what an IntUnaryOperator requires.

The compiler also can _infer_ a lambda parameter's type. For example, in the call to IntStream method filter from stream pipeline in Fig. 17.7

```java
IntStream.rangeClosed(1, 10)
        .filter(x -> x % 2 == 0)
        .map(x -> x * 3)
        .sum()
```

the target type is Predicate, which represents a method that takes one int parameter and returns a boolean result. In this case, the compiler _infers_ the lambda parameter x's type as int, because that's what an IntPredicate requires. We generally let the compiler infer the lambda parameter's type in our examples.

### Scope and Lambdas

Unlike methods, lambdas do not have their own scope. So, for example, you cannot shadow an enclosing method's local variables with lambda parameters that have the same names. A compilation error occurs in this case, because the method's local variables and the lambda parameters are in the same scope.

### Capturing Lambdas and Final Local Variables

A lambda that refers to a variable from the enclosing method (known as the lambda's lexical scope) is a capturing lambda. For such a lambda, the compiler captures the local variable's value and stores it with the lambda to ensure that the lambda can use the value when the lambda eventually executes. This is important, because you can pass a lambda to another method that executes the lambda after its lexical scope no longer exists.

Any local variable that a lambda refers to in its lexical scope must be final. Such a variable either can be explicitly declared final or it can be effectively final (Java SE 8). For an effectively final variable, the compiler infers that the local variable could have been declared final, because its enclosing method never modifies the variable after it's declared and initialized.

## 17.10 Stream<Integer> Manipulations

[This section requires the interface concepts introduced in Sections 10.9–10.10.]

So far, we've processed IntStreams. A Stream performs tasks on reference-type objects. IntStream is simply an int-optimized Stream that provides methods for common int operations. Figure 17.11 performs filtering and sorting on a Stream<Integer>, using techniques similar to those in prior examples, and shows how to place a stream pipeline's results into a new collection for subsequent processing. We'll work with Streams of other reference types in subsequent examples.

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

// sort values in ascending order with streams
System.out.printf("Sorted values: %s%n",
Arrays.stream(values)
.sorted()
.collect(Collectors.toList()));

// values greater than 4
List<Integer> greaterThan4 =
Arrays.stream(values)
.filter(value -> value > 4)
.collect(Collectors.toList());
System.out.printf("Values greater than 4: %s%n", greaterThan4);

// filter values greater than 4 then sort the results
System.out.printf("Sorted values greater than 4: %s%n",
Arrays.stream(values)
.filter(value -> value > 4)
.sorted()
.collect(Collectors.toList()));

// greaterThan4 List sorted with streams
System.out.printf(
"Values greater than 4 (ascending with streams): %s%n",
greaterThan4.stream()
.sorted()
.collect(Collectors.toList()));
   }
}
```

Original values: [2, 9, 5, 0, 3, 7, 1, 4, 8, 6]
Sorted values: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
Values greater than 4: [9, 5, 7, 8, 6]
Sorted values greater than 4: [5, 6, 7, 8, 9]
Values greater than 4 (ascending with streams): [5, 6, 7, 8, 9]

Fig. 17.11 | Demonstrating lambdas and streams with an array of Integers. (Part 2 of 2)

Throughout this example, we use the Integer array values (line 9) that's initialized with int values—the compiler boxes each int into an Integer object. Line 12 displays the contents of values before we perform any stream processing. Arrays method asList creates a List<Integer> view of the values array. The generic interface List (discussed in more detail in Chapter 16) is implemented by collections like ArrayList (Chapter 7). Line 12 displays the List<Integer>'s default String representation, which consists of square brackets ([ and ]) containing a comma-separated list of elements—we use this String representation throughout the example. We walk through the remainder of the code in Sections 17.10.1–17.10.5.

### 17.10.1 Creating a Stream<Integer>

Class Arrays stream method can be used to create a Stream from an array of objects—for example, line 16 produces a Stream<Integer>, because stream's argument is an array of Integers. Interface Stream (package java.util.stream) is a generic interface for performing stream operations on any *reference* type. The types of objects that are processed are determined by the Stream’s source.

Class Arrays also provides overloaded versions of method stream for creating IntStreams, LongStreams and DoubleStreams from int, long and double arrays or from ranges of elements in the arrays.

### 17.10.2 Sorting a Stream and Collecting the Results

The stream pipeline in lines 16–18

```java
Arrays.stream(values)
.sorted()
.collect(Collectors.toList())
```

uses stream techniques to sort the values array and collect the results in a List<Integer>. First, line 16 creates a Stream<Integer> from values. Next, line 17 calls Stream method sorted to sort the elements—this results in an intermediate Stream<Integer> with the values in ascending order. (Section 17.11.3 discusses how to sort in descending order.)

### Creating a New Collection Containing a Stream Pipeline’s Results

When processing streams, you often create new collections containing the results so that you can perform operations on them later. To do so, you can use Stream’s terminal operation collect (Fig. 17.11, line 18). As the stream pipeline is processed, method collect performs a mutable reduction operation that creates a List, Map or Set and modifies it by placing the stream pipeline’s results into the collection. You may also use the mutable reduction operation toArray to place the results in a new array of the Stream’s element type.

The version of method collect in line 18 receives as its argument an object that implements interface Collector (package java.util.stream), which specifies how to perform the mutable reduction. Class Collectors (package java.util.stream) provides static methods that return predefined Collector implementations. Collectors method toList (line 18) returns a Collector that places the Stream<Integer>’s elements into a List<Integer> collection. In lines 15–18, the resulting List<Integer> is displayed with an implicit call to its toString method.

A mutable reduction optionally performs a final data transformation. For example, in Fig. 17.8, we called IntStream method collect with the object returned by Collectors method joining. Behind the scenes, this Collector used a StringJoiner (package java.util) to concatenate the stream elements’ String representations, then called the StringJoiner’s toString method to transform the result into a String. We show additional Collectors in Section 17.12. For more predefined Collectors, visit:

https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html

### **17.10.3 Filtering a Stream and Storing the Results for Later Use**

The stream pipeline in lines 21–24 of Fig. 17.11

```java
List<Integer> greaterThan4 =
Arrays.stream(values)
.filter(value -> value > 4)
.collect(Collectors.toList());
```
