operator, for example, use it for operations that are conceptually similar to addition, like concatenating strings. If you write an expression like

```
s1 + s2
```

for two variables of type string, it is easy to think about this operation as one of adding the strings together. If, however, you redefine an operator in such a way that readers have no clue what it means, operator overloading can make programs essentially unreachable. It is therefore important to exercise restraint by using this feature only in circumstances where it enhances program readability.

The sections that follow illustrate how you can overload operators in your own type definitions, using the Point class from section 6.1 as the starting point for the examples and then moving on to add some useful operators to the Direction type introduced in Chapter 1.

# ## Overloading the insertion operator

As you can see from the point.h interface in Figure 6-2, the Point class exports a method called toString that converts a Point object into a string containing the coordinate values enclosed in parentheses. The primary purpose for including this method is to make it easy to display the value of a Point. When you're debugging a program, it is often convenient to display the value of a variable. To display the value of a Point variable named pt, all you need to do is add a statement to your program that looks something like this:

```
cout << "pt = " << pt.toString() << endl;
```

Operator overloading makes it possible to simplify this process even further. C++ already overloads the stream insertion operator << so that it can display strings along with the primitive types. If you overload this operator to support the Point class as well, you can simplify the preceding statement to

```
cout << "pt = " << pt << endl;
```

A minor change to be sure, but one that makes printing the value of a point require even less thought.

Each of the operators in C++ is associated with a function name used to define its overloaded behavior. In almost all cases, the function name consists of the keyword operator followed by the operator symbol. For example, if you want to redefine the + operator for some new type, you define a function named operator+ that takes arguments of that type. Similarly, you overload the insertion operator by supplying a new definition for the function operator<<.