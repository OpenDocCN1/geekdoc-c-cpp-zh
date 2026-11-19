Example 5.5 demonstrates that, by defining default values you are, in effect, overloading the function. The different versions of the function execute the same code, but with different values passed in for the later parameters.

So if you ran this program on May 14, 2011, it should show you the following output:

```
src/functions> gmake
src/functions> make
[ compiler linker messages ]
src/functions> ./functions
2011/5/14 2011/5/15
2011/8/23 2003/11/19
src/functions>
```

# 5.3 Operator Overloading

The keyword `operator` is used in C++ to define a new meaning for an operator symbol, such as +, -, *, /, and &=. Adding a new meaning to an operator symbol is a specialized form of overloading. Overloaded operators provide a more compact syntax for calling functions, leading to more readable code (assuming the operators are used in ways that are commonly understood).

It is possible to overload nearly all the existing operator symbols in C++. For example, suppose that you want to define a class `Complex` to represent complex numbers.1 To specify how to do the basic arithmetic operations with these objects, you could overload the four arithmetic operator symbols. In addition, you could overload the insertion symbol, `<<`, so that it uses a more stream-lined (if you'll pardon the pun) interface.

1 The set of complex numbers comprises all numbers of the form: a + bi, where a and b are real numbers and i is the square root of -1. Because that set includes such numbers for which b = 0, this shows that the real numbers are a subset of the complex numbers.

Complex numbers were introduced initially to describe the solutions to equations like x^2 - 6x + 25 = 0

Using the quadratic formula, you can easily determine that the roots of this equation are 3 + 4i and 3 - 4i.