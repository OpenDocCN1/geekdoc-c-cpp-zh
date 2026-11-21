# How to code Boolean expressions

When you code an expression that evaluates to a true or false value, that expression can be called a Boolean expression. Because you use Boolean expressions within the control structures you code, you need to learn how to code Boolean expressions before you learn how to code control structures.

# How to use the relational operators

Figure 5-1 shows how to use six relational operators to code a Boolean expression. These operators let you compare two operands, as illustrated by the examples in this figure. An operand can be any expression, including a variable, a literal, an arithmetic expression, or a keyword such as true or false.

The first six expressions in this figure use the equality operator (==) to test if the two operands are equal. To use this operator, you must code two equals signs instead of one. If you use a single equals sign instead, C++ performs an assignment operation and treats the outcome as true if the value assigned is nonzero and as false if the value assigned is zero. In most cases, that's not what you want.

Notice that the third expression tests if a string variable is equal to an undefined value. To do that, it compares the variable to the nullptr keyword. This keyword indicates that the variable doesn't point to an object. In other words, a value has not been assigned to the string.

The next expression uses the inequality operator (!=) to test if a variable is not equal to a string literal. The two expressions after that use the greater than operator (>) to test if a variable is greater than a numeric literal and the less than operator (<) to test if one variable is less than another. The last two expressions are similar, except they use the greater than or equal operator (>=) and less than or equal operator (<=) to compare operands.

If you want to include a Boolean variable in an expression, you often don't need to include the == or != operator. That's because a Boolean variable evaluates to a Boolean value by definition. So if isValid is a Boolean variable,

```
isValid
works the same as
isValid == true
```

When comparing numeric values, you usually compare values with the same data type. However, if you compare different types of numeric values, C++ will automatically cast the value with the less precise type to the more precise type. For example, if you compare an int value to a double value, the int value will be cast to a double value before the comparison is performed.

If you're coming from another programming language such as Java, you may be surprised to find that you can also use some of these operators on strings, which are actually String objects. This is possible because the C++ language allows classes and structures to define operators. In this case, since the String class defines the == and != operators, you can use these operators on strings.