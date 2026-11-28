```
Length Length::operator++()
{
    len_inches++;
    return *this;
}
```

Given this overload, the user-friendly notation ++b is equivalent to the call b.operator++(). Either notation may be used in your program.

# Overloading the Postfix ++ Operator

The postfix increment operator b++ also increments the length of b but differs from the prefix version in that it returns the value that the object had prior to being incremented. Overloading the postfix operator is only slightly different from overloading the prefix version. Here is the function that overloads the postfix operator for the Length class:

```
Length Length::operator++(int)
{
    Length temp = *this;
    len_inches++;
    return temp;
}
```

The first difference you will notice is that the function has a dummy parameter of type int that is never used in the body of the function. This is a convention that tells the compiler that the increment operator is being overloaded in postfix mode. The second difference is the use of a temporary local variable temp to capture the value of the object before it is incremented. This value is saved and is later returned by the function.

# Overloading the Stream Insertion and Extraction Operators

Overloading the stream insertion operator << is convenient because it allows values of objects to be converted into text and output to cout, to a file object, or to any object of a class that derives from ostream. In the presence of appropriate overloads, the statements

```
Length b(4, 8), c(2, 5);
cout << b;
cout << b + c;
```

appear to the compiler as

```
Length b(4, 8), c(2, 5);
operator<<(cout, b);
operator<<(cout, b + c);
```

This equivalence has the following implications:

+   1. The overloaded operator << takes two parameters, the first of which is an ostream object and the second of which is an object of the class for which the operator is being overloaded. For the Length class, the prototype would be operator<<(ostream &strm, Length a).