Here's how you could use the not2<B> template to define a binary predicate for use with the sort() algorithm:

```
sort(v.begin(), v.end(), not2(greater<string>()));
```

The argument to the not2 constructor is greater<string>(), which is a call to the constructor for the greater<string> class type, so the sort() function will sort using "not greater than" as the comparison between objects in the container, v.

The functional header also defines function objects for performing arithmetic operations on elements. You would typically use these to apply operations to sequences of numerical values using the transform() algorithm that is defined in the algorithm header. These function objects are described in the following table, where the parameter T specifies the type of the operands.

| FUNCTION OBJECT TEMPLATE | DESCRIPTION |
| :--- | :--- |
| plus<T> | Calculates the sum of two elements of type T. |
| minus<T> | Calculates the difference between two elements of type T by subtracting the second operand from the first. |
| multiplies<T> | Calculates the product of two elements of type T. |
| divides<T> | Divides the first operand of type T by the second operand of type T. |
| modulus<T> | Calculates the remainder after dividing the first operand of type T by the second. |
| negate<T> | Returns the negative of the operand of type T. |

To make use of these you need to apply the transform() function, and I'll explain how this works in the next section.

# MORE ON ALGORITHMS

The algorithm and numeric headers define a large number of algorithms. The algorithms in the numeric header are primarily devoted to processing arrays of numerical values, whereas those in the algorithm header are more general purpose and provide such things as the ability to search, sort, copy, and merge sequences of objects specified by iterators. There are far too many to discuss in detail in this introductory chapter, so I'll just introduce a few of the most useful algorithms from the algorithm header to give you a basic idea of how they can be used.

You have already seen the sort() and copy() algorithms from the algorithm header in action. Let's take a brief look at a few other of the more interesting functions in the algorithm header.