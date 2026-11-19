
5 Rational r1(2, 3);
6 Rational r4 = r1++; // Postfix increment
8 cout << "r1 is " << r1.toString() << endl;
9 cout << "r4 is " << r4.toString() << endl;
```

should display

![](img/a3e51f581794c1a71fc8822a36605679_560_0.png)

How does C++ distinguish the prefix ++ or -- function operators from the postfix ++ or -- function operators? C++ defines postfix ++/-- function operators with a special dummy parameter of the int type and defines the prefix ++ function operator with no parameters as follows:

```cpp
Rational& operator++();
Rational operator++(int dummy)
```

Note that the prefix ++ and -- operators are Lvalue operators, but the postfix ++ and -- operators are not. These prefix and postfix ++ operator functions can be implemented as follows:

```cpp
1 // Prefix increment
2 Rational& Rational::operator++()
3 {
4   numerator += denominator;
5   return *this;
6 }
7
8 // Postfix increment
9 Rational Rational::operator++(int dummy)
10 {
11   Rational temp(numerator, denominator);
12   numerator += denominator;
13   return temp;
14 }
```

In the prefix ++ function, line 4 adds the denominator to the numerator. This is the new numerator for the calling object after adding 1 to the Rational object. Line 5 returns the calling object.

In the postfix ++ function, line 11 creates a temporary Rational object to store the original calling object. Line 12 increments the calling object. Line 13 returns the original calling object.

- 14.11 What should be the function signature for the prefix ++ operator? for the postfix ++ operator?

- 14.12 Suppose you implement the postfix ++ as follows

```cpp
Rational Rational::operator++(int dummy)
{
  Rational temp(*this);
  add(Rational(1, 0));
  return temp;
}
```

Is this implementation correct? If so, compare it with the implementation in the text; which one is better?

## 14.8 friend Functions and friend Classes

You can define a friend function or a friend class to enable it to access private members in another class.

C++ allows you to overload the stream insertion operator (`<<`) and the stream extraction operator (`>>`). These operators must be implemented as friend nonmember functions. This section introduces friend functions and friend classes to prepare you to overload these operators.

Private members of a class cannot be accessed from outside the class. Occasionally, it is convenient to allow some trusted functions and classes to access a class's private members. C++ enables you to use the friend keyword to define friend functions and friend classes so that these trusted functions and classes can access another class's private members.

Listing 14.4 gives an example that defines a friend class.

```cpp
#ifndef DATE_H
#define DATE_H
class Date
{
public:
    Date(int year, int month, int day)
    {
        this->year = year;
        this->month = month;
        this->day = day;
    }
    friend class AccessDate;
private:
    int year;
    int month;
    int day;
};
#endif
```

The AccessDate class (line 4) is defined as a friend class. So, you can directly access private data fields year, month, and day from the AccessDate class in Listing 14.5.

```cpp
#include <iostream>
#include "Date.h"
using namespace std;

class AccessDate
{
public:
    static void p()
    {
        Date birthDate(2010, 3, 4);
        birthDate.year = 2000;
        cout << birthDate.year << endl;
    }
}

int main()
{
   AccessDate::p();

   return 0;
}
```

The AccessDate class is defined in lines 5–14. A Date object is created in the class. Since AccessDate is a friend class of the Date class, the private data in a Date object can be accessed in the AccessDate class (lines 11–12). The main function invokes the static function AccessDate::p() in line 18.

Listing 14.6 gives an example of how to use a friend function. The program defines the Date class with a friend function p (line 13). Function p is not a member of the Date class but can access the private data in Date. In function p, a Date object is created in line 23, and the private field date year is modified in line 24 and retrieved in line 25.

### LISTING 14.6 TestFriendFunction.cpp

```cpp
#include <iostream>
using namespace std;

class Date
{
public:
   Date(int year, int month, int day)
   {
      this->year = year;
      this->month = month;
      this->day = day;
   }

   friend void p();

private:
   int year;
   int month;
   int day;
};

void p()
{
   Date date(2010, 5, 9);
   date.year = 2000;
   cout << date.year << endl;
}

int main()
{
   p();

   return 0;
}
```

- 14.13 How do you define a friend function to access a class's private members?

- 14.14 How do you define a friend class to access a class's private members?

## 14.9 Overloading the << and >> Operators

The stream extraction (>>) and insertion (<<) operators can be overloaded for performing input and output operations.

So far, in order to display a Rational object, you invoke the toString() function to return a string representation for the Rational object and then display the string. For example, to display a Rational object r, you write

```cpp
cout << r.toString();
```

Wouldn't it be nice to be able to display a Rational object directly using a syntax like the following?

```cpp
cout << r;
```

The stream insertion operator (<<) and the stream extraction operator (>>) are just like other binary operators in C++. cout << r is actually the same as <<(cout, r) or operator<<(cout, r).

Consider the following statement:

```cpp
r1 + r2;
```

The operator is + with two operands r1 and r2. Both are instances of the Rational class. So, you can overload the + operator as a member function with r2 as the argument. However, for the statement

```cpp
cout << r;
```

the operator is << with two operands cout and r. The first operand is an instance of the ostream class, not the Rational class. So, you cannot overload the << operator as a member function of the Rational class. However, you can define the function as a friend function of the Rational class in the Rational.h header file:

```cpp
friend ostream& operator<<(ostream& out, const Rational& rational);
```

Note that this function returns a reference of ostream, because you may use the << operator in a chain of expressions. Consider the following statement:

```cpp
cout << r1 << " followed by " << r2;
```

This is equivalent to

```cpp
((cout << r1) << " followed by ") << r2;
```

For this to work, cout << r1 must return a reference of ostream. So, the function << can be implemented as follows:

```cpp
ostream& operator<<(ostream& out, const Rational& rational)
{
    out << rational.numerator << "/" << rational.denominator;
    return out;
}
```

Similarly, to overload the >> operator, define the following function header in the Rational.h header file:

```cpp
friend istream& operator>>(istream& in, Rational& rational);
```

Implement this function in Rational.cpp as follows:

```cpp
istream& operator>>(istream& in, Rational& rational)
{
    cout << "Enter numerator: ";
    in >> rational.numerator;
    cout << "Enter denominator: ";
    in >> rational.denominator;
    return in;
}
```

The following code gives a test program that uses the overloaded << and >> functions operators.

```cpp
1 Rational r1, r2;
2 cout << "Enter first rational number" << endl;
3 cin >> r1;
4
5 cout << "Enter second rational number" << endl;
6 cin >> r2;
7
8 cout << r1 << " + " << r2 << " = " << r1 + r2 << endl;
```

![](img/a3e51f581794c1a71fc8822a36605679_564_0.png)

Line 3 reads values to a rational object from cin. In line 8, r1 + r2 is evaluated to a new rational number, which is then sent to cout.

## Check Point

- 14.15 What should be the function signature for the << operator? for the >> operator?

- 14.16 Why should the << and >> operators be defined as nonmember functions?

- 14.17 Suppose you overload the << operator as follows:

```cpp
ostream& operator<<(ostream& stream, const Rational& rational)
{
    stream << rational.getNumerator() << " / "
           << rational.getDenominator();
    return stream;
}
```

Do you still need to define
friend ostream& operator<<(ostream& stream, Rational& rational)
in the Rational class?
