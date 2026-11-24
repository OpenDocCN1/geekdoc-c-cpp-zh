```
date1 is greater than date2
date2 is less than date1
date1 is equal to date1
```

As you can see, objects of class Date can now be compared using the relational operators <, >, and ==. In these examples, the operand to the left of the operator is passed as the argument to the first operand in the function; that is, it is the object to which the function is applied. The operand to the right of the operator is passed as the argument to the parameter in the function's parameter list.

Here are some guidelines for overloading operators:

+   1. All C++ operators may be overloaded except ::, ,, sizeof, and ?.:

+   2. One operand of the overloaded operator must be a class instance.

+   3. You cannot change the standard order of operator precedence, define new operator symbols, change the number of operands of an operator, or change an operator's associativity.

+   4. Overloading unary operators: If data is of type SomeClass, and you want to overload, say, the unary minus operator, then you would write the operator function heading as data.operator-(). The empty parameter list tells the compiler that you mean the unary version of the minus operator. When you invoke the overloaded unary minus, the operand to the right of the operator is the object to which the function is applied.2

+   5. Overloading binary operators: If data is of type SomeClass and you have overloaded, say, the addition operator (+) in class SomeClass, then data + otherData is equivalent to data.operator+(otherData).

As we noted in Guideline 1, all but a few of the C++ operators can be overloaded, including assignment, array indexing, function calls, pointer dereferencing, and the stream (shift) operators. You should consult a C++ reference before attempting to overload 0, [], ->, <<, and >>, as some additional considerations arise with these operators that we do not cover here.

# Using *this

In the preceding example, the > function is basically identical to the < function except that we used the > relational operator in all of the if statements. Once << has been defined for Date, it would be nice if we could avoid checking every member of a Date, and just write the body of the > function as follows:

```
return otherDate < thisDate; // Would be nice, but doesn't work
```

The problem with this statement is that thisDate isn't defined anywhere. How can we refer to a whole object from within itself? C++ solves this problem by providing a reserved

2. For the increment and decrement operators, this syntax overloads their prefix (e.g., ++x) forms. Early C++ compilers did not allow overloading of the postfix (i.e., x++) forms of + and -. Newer compilers, however, support a heading of the form date::operator++(int dummy). Nothing is actually passed to the parameter dummy, and it automatically has the value 0. The name of the parameter doesn't have to be dummy; any identifier will work. The presence of this unused int parameter is just a syntactic trick to signal to the compiler that the function should be applied to the object to the left of the operator.