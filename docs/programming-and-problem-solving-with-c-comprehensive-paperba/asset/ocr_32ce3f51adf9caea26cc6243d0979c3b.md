6. If both a void function and a value-returning function are acceptable, use the form you feel more comfortable implementing.

Value-returning functions were included in C++ to provide a way of simulating the mathematical concept of a function. The C++ standard library supplies a set of commonly used mathematical functions through the header file `cmath`. A list of these appears in Appendix C.

+   9.4.1 If a module has three In parameters and one Out parameter, should it be implemented as a void function or a value-returning function? (p. 432)
+   9.4.2 What distinguishes a value-returning function from a void function? (pp. 422–424)
+   9.4.3 Given the following function heading, how would you write a call to it that will pass it the value 98.6 and assign the result to the variable `fever`? (pp. 422–424)
+   `bool TempCheck(float temp)`
+   9.4.4 How many values are returned from a value-returning function? (p. 422)
+   9.4.5 What is a function value type? (p. 422)
+   9.4.6 What are the two forms of the Return statement? (p. 423)

# 9.5 Type Coercion in Assignments, Argument Passing, and Return of a Function Value

In general, promotion of a value from one type to another does not cause loss of information. Think of promotion as the process of moving your baseball cards from a small shoe box to a larger shoe box. All of the cards still fit into the new box and there is room to spare. By comparison, demotion (or narrowing) of data values can potentially cause loss of information. Demotion is like moving a shoe box full of baseball cards into a smaller box—something has to be thrown out.

> Demotion (narrowing): The conversion of a value from a “higher” type to a “lower” type according to a programming language’s precedence of data types. Demotion may cause loss of information.

Considering the assignment operation

```
v = e
```

where `v` is a variable and `e` is an expression. Regarding the data types of `v` and `e`, there are three possibilities:

+   1. If the types of `v` and `e` are the same, no type coercion is necessary.
+   2. If the type of `v` is “higher” than that of `e`, then the value of `e` is promoted to `v`’s type before being stored into `v`.
+   3. If the type of `v` is “lower” than that of `e`, the value of `e` is demoted to `v`’s type before being stored into `v`.

Demotion, which you can think of as shrinking a value, may cause loss of information:

+   - Demotion from a longer integral type to a shorter integral type (such as from `long` to `int`) results in discarding the leftmost (most significant) bits in the binary number representation. The result may be a drastically different number.
+   - Demotion from a floating-point type to an integral type causes truncation of the fractional part (and an undefined result if the whole-number part will not fit into the destination variable). The result of truncating a negative number varies from one machine to another.