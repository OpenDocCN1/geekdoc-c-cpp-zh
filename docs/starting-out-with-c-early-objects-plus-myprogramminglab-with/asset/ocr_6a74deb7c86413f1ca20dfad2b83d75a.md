Of the three objects, wildcat, cat, and tiger, which is calling the operator+ function? Which object is passed as an argument into the function?

+   11.20 What does the use of a dummy parameter in a unary operator function indicate to the compiler?
+   11.21 Describe the values that should be returned from functions that overload relational operators.
+   11.22 What is the advantage of overloading the << and >> operators?
+   11.23 What type of object should an overloaded << operator function return?
+   11.24 What type of object should an overloaded >> operator function return?
+   11.25 If an overloaded << or >> operator accesses a private member of a class, what must be done in the class's declaration?
+   11.26 Assume the class NumList has overloaded the [] operator. In the expression below, list1 is an instance of the NumList class:
+   list1[25]
+   Rewrite this expression to explicitly call the function that overloads the [] operator.
+   11.27 When overloading a binary operator such as + or – as an instance member function of a class, what object is passed into the operator function's parameter?
+   11.28 Explain why overloaded prefix and postfix ++ and -- operator functions should return a value.
+   11.29 How does C++ tell the difference between an overloaded prefix and postfix ++ or -- operator function?
+   11.30 Overload the function call operator () (int i, int j) for the IntArray class of Program 11-13 to return the sum of all array entries in positions i through j.

# 11.7 Type Conversion Operators

> CONCEPT: Special operator functions may be written to convert a class object to any other type.

As you’ve already seen, operator functions allow classes to work more like built-in data types. Another capability that operator functions can give classes is automatic type conversion.

Data type conversion happens “behind the scenes” with the built-in data types. For instance, suppose a program uses the following variables:

```
int i;
double d;
```

The following statement automatically converts the value in i to a double and stores it in d:

```
d = i;
```

Likewise, the following statement converts the value in d to an integer (truncating the fractional part) and stores it in i:

```
i = d;
```