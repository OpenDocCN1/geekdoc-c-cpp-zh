# Another run:

```
Enter two integers
-5
10
num1 is less than num2
```

# Last run:

```
Enter two integers
2020
2020
They're equal
```

# Analysis

Focus on Line 11, which uses the three-way comparison operator <=>. The result of the comparison is assigned to the variable resultOfComparison. You use auto to let the compiler automatically deduce the type of the result from the nature of the operands. For integer operands, as in this example, the result of the operation is stored by the compiler in a variable of type std::strong_ordering. The example demonstrates how one usage of the operator <=> produces results that otherwise needed three operations (<, >, and ==) in Listing 5.3.

# Note

Some compilers (notably clang++ as of this writing) require you to include <compare> when using the three-way comparison operator <=>, as shown in Line 1 in Listing 5.4. This header defines the return types std::strong_ordering or std::partial_ordering.

# Tip

The <=> operator is informally called the spaceship operator due to its appearance!

# Logical Operations NOT, AND, OR, and XOR

Logical NOT operation is supported by the operator ! and works on a single operand. Table 5.2 is the truth table for a logical NOT operation, which, as expected, simply inverses the supplied Boolean flag.

# Table 5.2 Truth Table of Logical NOT Operation