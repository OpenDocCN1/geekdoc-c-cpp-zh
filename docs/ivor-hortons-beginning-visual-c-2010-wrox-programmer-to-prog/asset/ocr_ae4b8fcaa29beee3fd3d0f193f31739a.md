Finally, you calculate the sum of the values in the numbers container in the output statement using the accumulate() algorithm:

```
cout << endl << "The sum of these values is "
     << accumulate(numbers.begin(), numbers.end(), 0) << endl;
```

You specify the range of values to be summed by the begin() and end() iterators for the container, and the initial value for the sum is zero. If you wanted the average rather than the sum, this is easy too, using the expression:

```
accumulate(numbers.begin(), numbers.end(), 0)/numbers.size()
```

# MORE ON FUNCTION OBJECTS

The functional header defines an extensive set of templates for creating function objects that you can use with algorithms and containers. I won't discuss them in detail, but I'll summarize the most useful ones. The function objects for comparisons are shown in the following table.

| FUNCTION OBJECT TEMPLATE | DESCRIPTION |
| :--- | :--- |
| `less<T>` | Creates a binary predicate representing the `<` operation between objects of type `T`. For example, `less<string>()` defines a function object for comparing objects of type `string`. |
| `less_equal<T>` | Creates a binary predicate representing the `<=` operation between objects of type `T`. For example, `less_equal<double>()` defines a function object for comparing objects of type `double`. |
| `equal<T>` | Creates a binary predicate representing the `==` operation between objects of type `T`. |
| `not_equal<T>` | Creates a binary predicate representing the `!=` operation between objects of type `T`. |
| `greater_equal<T>` | Creates a binary predicate representing the `>=` operation between objects of type `T`. |
| `greater<T>` | Creates a binary predicate representing the `>` operation between objects of type `T`. |
| `not2<B>` | Creates a binary predicate that is the negation of a binary predicate of type `B`. For example, `not2(less<int>())` creates a binary predicate for comparing objects of type `int` that returns `true` if the left operand is not less than the right operand. The template type parameter value `B` is deduced from the type of the constructor argument. |