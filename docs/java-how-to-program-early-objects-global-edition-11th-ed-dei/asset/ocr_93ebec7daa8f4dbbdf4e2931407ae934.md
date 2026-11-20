| Interface | Description |
|---|---|
| Function<T,R> | Represents a one-parameter method that performs a task on the parameter and returns a result—possibly of a different type than the parameter. The lambda you passed to IntStream method mapToObj (Section 17.6) implemented interface IntFunction—an int-specialized version of function. Later sections present several more examples of Functions. |
| Predicate<T> | Represents a one-parameter method that returns a boolean result. Determines whether the parameter satisfies a condition. The lambda you passed to IntStream method filter (Section 17.4) implemented interface IntPredicate—an int-specialized version of Predicate. Later sections present several more examples of Predicates. |
| Supplier<T> | Represents a no-parameter method that returns a result. Often used to create a collection object in which a stream operation's results are placed. You'll see several examples of Suppliers starting in Section 17.13. |
| UnaryOperator<T> | Represents a one-parameter method that returns a result of the same type as its parameter. The lambdas you passed in Section 17.3 to IntStream method map implemented IntUnaryOperator—an int-specialized version of UnaryOperator. Later sections present several more examples of UnaryOperators. |

Fig. 17.10 | The six basic generic functional interfaces in package java.util.function.

# 17.9 Lambdas: A Deeper Look

# Type Inference and a Lambda's Target Type

Lambda expressions can be used anywhere functional interfaces are expected. The Java compiler can usually _infer_ the types of a lambda's parameters and the type returned by a lambda from the context in which the lambda is used. This is determined by the lambda's target type—the functional-interface type that's expected where the lambda appears in the code. For example, in the call to IntStream method map from stream pipeline in Fig. 17.4

```
```java
IntStream.rangeClosed(1, 10)
        .map((int x) -> {return x * 2;})
        .sum()
```
```

the target type is IntUnaryOperator, which represents a method that takes one int parameter and returns an int result. In this case, the lambda parameter's type is explicitly declared to be int and the compiler _infers_ the lambda's return type as int, because that's what an IntUnaryOperator requires.

The compiler also can _infer_ a lambda parameter's type. For example, in the call to IntStream method filter from stream pipeline in Fig. 17.7

```
```java
IntStream.rangeClosed(1, 10)
        .filter(x -> x % 2 == 0)
        .map(x -> x * 3)
        .sum()
```
```

the target type is Predicate, which represents a method that takes one int parameter and returns a boolean result. In this case, the compiler _infers_ the lambda parameter x's type