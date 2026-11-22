```
Input-Output:
sl = abc
s2 = xyz
After Concatenation
abcxyz
```

# Explanation

In Program 15.6, the class string is defined with a member data str, an array of char type. An object of string type can thus represent a string. We know how the built-in function strcat() works. It appends one string at the end of another string. The program overloads += operator to concatenate two strings with the following function:

```
void operator += (string& s)
{
strcat(str, s.str);
}
```

The function requires an object of string type as its argument. Within the body of the function strcat() is invoked to append the string s.str where s, an object of string type is the formal argument to the function, to the end of str.

# 15.5 Overloading >> and << Operators

Suppose a is a variable of basic type, the statement cin >> a; enables us to accept a value into the variable and the statement cout << a; displays the value of the variable. Suppose b is an object of some derived type. Can we use the statement cin >> b; to accept the members of the object? And can we use the statement cout << b; to display the members of the object? The answer is No. It is because the operators do not know about the derived type. However, if the operators are overloaded in the class we can use the statements.

The operators are overloaded using friend functions. The friend function which overloads >> operator takes a reference to istream object and a reference to derived type object and returns the reference to the istream object. The friend function which overloads << operator takes a reference to ostream object and a reference to derived type object and returns the reference to the ostream object.

# Program 15.7 To Overload >> and << Operators

```
#include <iostream.h>

class date
{
private:
int d, m , y;

public:
friend istream& operator >> (istream& is, date& dt)
{
is >> dt.d >> dt.m >> dt.y;
```