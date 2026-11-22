The most valuable commodity in a programming environment is the programmers’ time. Programmers are paid well to ensure that their systems operate as expected. They concern themselves with two other commodities—computer memory and program run time. In the past, programmers tried to save memory because it was an expensive resource. Over time, the cost of storage has been greatly reduced, but reducing the size of objects is still important, especially when objects are sent over data communication lines. Additionally, speed of operation is important in programs that use many instructions to operate on large quantities of data. This chapter discusses features of the C++ language that allow programmers to save time and memory within their programs—creating enumerations, manipulating bits, and using recursion.

# USING ENUMERATIONS

A data type is a set of values and the operations that can be performed on those values. For example, the int data type represents all the values from approximately -2,000,000,000 to +2,000,000,000. When you declare a variable or constant to be an int, you also declare the set of operations you can perform with it, for example + and *. In this book, you have worked with many built-in C++ data types including int, double, and bool.

In C++ you also can create your own data types. You have created both structures and classes throughout this book and defined operations that can be performed with them by creating functions and overloading operators. For example, you can create a Student class and define the greater than (>) operator to compare the grade point averages of two Student objects.

30 You first learned about data types and the values that can be represented by an int in Chapter 1.

An enumeration type is an additional type you can create in C++. An enumeration is a programmer-defined set of integer constants represented by identifiers. The named constants are called enumerators. In C++ programs, you might want to create an enumeration when you have a list of values that can carry useful identifiers. For example, if seven values represent the days of the week in an application, it might be convenient for you to refer to 0 as SUN and 1 as MON.

You create an enumeration using the keyword enum followed by a type name, and, in curly braces, a list of identifiers that represent numeric values. For example, the following enumeration gives the values 0 through 6 to the identifiers SUN, MON, and so on:

```
enum Days (SUN, MON, TUE, WED, THU, FRI, SAT);
```

The values of enumeration constants start at 0 by default, but you can assign a different starting value. For example, because users typically think of January as month 1 and not month 0, you can create a Months enumeration as follows:

```
enum Months (JAN = 1, FEB, MAR, APR, MAY, JUN, JUL, AUG, SEP, OCT, NOV, DEC);
```

In this case, each month identifier is represented by its “natural” value—for example, OCT is 10. Whether they begin with 0 or some other value, by default each subsequent value in an enumeration is one larger than the previous one. (However, you can assign different values.) Thus, in the Months enumerator above, you could assign 2 to FEB, 3 to MAR, and so on, but, if the months are listed in order, there is no need to make any explicit assignments after JAN.