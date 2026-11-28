Just like officers in the military, data types are ranked. One data type outranks another if it can hold a larger number. For example, a float outranks an int and a double outranks a float. Table 3-7 lists the data types in order of their rank, from highest to lowest.

| Data Type |
|-----------|
| long double |
| double |
| float |
| unsigned long |
| long |
| unsigned int |
| int |

One exception to the ranking in Table 3-7 is when an int and a long are the same size. In that case, an unsigned int outranks long because it can hold a higher value.

When C++ is working with an operator, it strives to convert the operands to the same type. This implicit, or automatic, conversion is known as type coercion. When a value is converted to a higher data type, it is said to be promoted. To demote a value means to convert it to a lower data type. Let's look at the specific rules that govern the evaluation of mathematical expressions.

**Rule 1:** char, short, and unsigned short values are automatically promoted to int values.

You will notice that char, short, and unsigned short do not appear in Table 3-7. That's because anytime values of these data types are used in a mathematical expression, they are automatically promoted to an int.*

**Rule 2:** When an operator works with two values of different data types, the lower-ranking value is promoted to the type of the higher-ranking value.

In the following expression, assume that years is an int variable and interestRate is a double variable:

```
years * interestRate
```

Before the multiplication takes place, the value in years will be promoted to a double.

**Rule 3:** When the final value of an expression is assigned to a variable, it will be converted to the data type of that variable.

In the following statement, assume that area is a long int variable, while length and width are both int variables:

```
area = length * width;
```

Because the values stored in length and width are the same data type, neither one will be converted to any other data type. The result of the multiplication, however, will be promoted to long so it can be stored in area.

* The only exception to this rule is when an unsigned short holds a value larger than can be held by an int. This can happen on systems where a short is the same size as an int. In this case, the unsigned short is promoted to unsigned int.