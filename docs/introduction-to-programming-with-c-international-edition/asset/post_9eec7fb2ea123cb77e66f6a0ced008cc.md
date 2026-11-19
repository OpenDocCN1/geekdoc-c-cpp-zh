
To reduce a rational number to its lowest terms, you need to find the greatest common divisor (GCD) of the absolute values of its numerator and denominator and then divide both numerator and denominator by this value. You can use the function for computing the GCD of two integers n and d, as suggested in Listing 6.4, GreatestCommonDivisor.cpp. The numerator and denominator in a Rational object are reduced to their lowest terms.

As usual, we first write a test program to create Rational objects and test the functions in the Rational class. Listing 14.1 shows the header file for the Rational class, and Listing 14.2 is a test program.

### LISTING 14.1 Rational.h

```cpp
#ifndef RATIONAL_H
#define RATIONAL_H
#include <string>
using namespace std;

class Rational
{
public:
    Rational(int numerator, int denominator);
    int getNumerator() const;
    int getDenominator() const;
    Rational add(const Rational& secondRational) const;
    Rational subtract(const Rational& secondRational) const;
    Rational multiply(const Rational& secondRational) const;
    Rational divide(const Rational& secondRational) const;
    int compareTo(const Rational& secondRational) const;
    bool equals(const Rational& secondRational) const;
    int intValue() const;
    double doubleValue() const;
    string toString() const;

private:
    int numerator;
    int denominator;

    static int gcd(int n, int d);
};

#endif
```

### LISTING 14.2 TestRational1Class.cpp

```cpp
#include <iostream>
#include "Rational.h"
using namespace std;

int main()
{
// Create and initialize two rational numbers r1 and r2
Rational r1(4, 2);
Rational r2(2, 3);

// Test toString, add, subtract, multiply, and divide
cout << r1.toString() << " + " << r2.toString() << " = "
<< r1.add(r2).toString() << endl;
cout << r1.toString() << " - " << r2.toString() << " = "
<< r1.subtract(r2).toString() << endl;
cout << r1.toString() << " * " << r2.toString() << " = "
<< r1.multiply(r2).toString() << endl;
cout << r1.toString() << " / " << r2.toString() << " = "
<< r1.divide(r2).toString() << endl;
// Test intValue and double
cout << "r2.intValue() is " << r2.intValue() << endl;
cout << "r2.doubleValue() is " << r2.doubleValue() << endl;
// Test compareTo and equal
cout << "r1.compareTo(r2) is " << r1.compareTo(r2) << endl;
cout << "r2.compareTo(r1) is " << r2.compareTo(r1) << endl;
cout << "r1.compareTo(r1) is " << r1.compareTo(r1) << endl;
cout << "r1.equals(r1) is " << r1.equals(r1) << endl;
cout << (r1.equals(r1) ? "true" : "false") << endl;
cout << "r1.equals(r2) is " << r1.equals(r2) << endl;
cout << (r1.equals(r2) ? "true" : "false") << endl;
return 0;
}
```

```
2 + 2/3 = 8/3
2 - 2/3 = 4/3
2 * 2/3 = 4/3
2 / 2/3 = 3
r2.intValue() is 0
r2.doubleValue() is 0.666667
r1.compareTo(r2) is 1
r2.compareTo(r1) is -1
r1.compareTo(r1) is 0
r1.equals(r1) is true
r1.equals(r2) is false
```

The **main** function creates two rational numbers, **r1** and **r2** (lines 8-9), and displays the results of **r1 + r2**, **r1 - r2**, **r1 x r2**, and **r1 / r2** (lines 12-19). To perform **r1 + r2**, invoke new **Rational** object to return a new **Rational** object. Similarly, **r1.subtract(r2)** creates a new **Rational** object for **r1 - r2**, **r1.multiply(r2)** for **r1 x r2**, and **r1.divide(r2)** for **r1 / r2**.

The **intValue()** function displays the **int** value of **r2** (line 22). The **doubleValue()** function displays the **double** value of **r2** (line 23). Invoking **r1.compareTo(r2)** (line 26) returns **1**, since **r1** is greater than **r2**. Invoking **r2.compareTo(r1)** (line 27) returns **-1**, since **r2** is less than **r1**. Invoking **r1.compareTo(r1)** (line 28) returns **0**, since **r1** is equal to **r1**. Invoking **r1.equals(r1)** (line 29) returns **true**, since **r1** is equal to **r1**. Invoking **r1.equals(r2)** (line 30) returns **false**, since **r1** and **r2** are not equal.

The **Rational** class is implemented in Listing 14.3.

### LISTING 14.3 Rational.cpp

```cpp
#include "Rational.h"
#include <sstream> // Used in toString to convert numbers to strings
#include <cstdlib> // For the abs function
Rational::Rational() // no-arg constructor
{
    numerator = 0; // initialize data fields
    denominator = 1;
}
Rational::Rational(int numerator, int denominator)
{
    int factor = gcd(numerator, denominator);
    this->numerator = ((denominator > 0) ? 1 : -1) * numerator / factor;
    this->denominator = abs(denominator) / factor;
}

int Rational::getNumerator() const
{
    return numerator;
}

int Rational::getDenominator() const
{
    return denominator;
}

// Find GCD of two numbers
int Rational::gcd(int n, int d)
{
    int n1 = abs(n);
    int n2 = abs(d);
    int gcd = 1;
    for (int k = 1; k <= n1 && k <= n2; k++)
    {
        if (n1 % k == 0 && n2 % k == 0)
            gcd = k;
    }
    return gcd;
}


Rational Rational::add(const Rational& secondRational) const
{
    int n = numerator * secondRational.getDenominator() +
       denominator * secondRational.getNumerator();
    int d = denominator * secondRational.getDenominator();
    return Rational(n, d);
}


Rational Rational::subtract(const Rational& secondRational) const
{
    int n = numerator * secondRational.getDenominator() -
       denominator * secondRational.getNumerator();
    int d = denominator * secondRational.getDenominator();
    return Rational(n, d);
}


Rational Rational::multiply(const Rational& secondRational) const
{
    int n = numerator * secondRational.getNumerator();
    int d = denominator * secondRational.getDenominator();
    return Rational(n, d);
}


Rational Rational::divide(const Rational& secondRational) const
{
    int n = numerator * secondRational.getDenominator();
    int d = denominator * secondRational.getNumerator();
    return Rational(n, d);
}

int Rational::compareTo(const Rational& secondRational) const
{
    Rational temp = subtract(secondRational);

    if (temp.getNumerator() < 0)
        return -1;
    else if (temp.getNumerator() == 0)
        return 0;
    else
        return 1;
}

bool Rational::equals(const Rational& secondRational) const
{
    if (compareTo(secondRational) == 0)
        return true;
    else
        return false;
}

int Rational::intValue() const
{
    return getNumerator() / getDenominator();
}

double Rational::doubleValue() const
{
    return 1.0 * getNumerator() / getDenominator();
}

string Rational::toString() const
{
    stringstream ss;
    ss << numerator;
    if (denominator > 1)
        ss << "/" << denominator;
    return ss.str();
}
```

The rational number is encapsulated in a Rational object. Internally, a rational number is represented in its lowest terms (lines 13–14), and the numerator determines its sign (line 13). The denominator is always positive (line 14).

The gcd() function (lines 28–41) is private; it is not intended for use by clients. The gcd() function is only for internal use by the Rational class. The gcd() function is also static, since it is not dependent on any particular Rational object.

The abs(x) function (lines 30–31) is defined in the standard C++ library that returns the absolute value of x.

Two Rational objects can perform add, subtract, multiply, and divide operations. These functions return a new Rational object (lines 43–71).

The compareTo(&secondRational) function (lines 73–82) compares this rational number to the other rational number. It first subtracts the second rational from this rational and saves the result in temp (line 75). Return -1, 0, or 1, if temp's numerator is less than, equal to, or greater than 0.

The equals(const Rational&) function (lines 84–90) utilizes the compareTo function to compare this rational number to the other one. If this function returns 0, the equals function returns true; otherwise, it returns false.

The functions intValue and doubleValue return an int and a double value, respectively, for this rational number (lines 92–100).

The toString() function (lines 102–111) returns a string representation of a Rational object in the form numerator/denominator or simply numerator if denominator is 1. The string stream is used here to convert a number into a string, which was introduced in Section 10.2.1, “Converting Numbers to Strings.”

The numerator and denominator are represented using two variables. We can represent them also using an array of two integers. See Programming Exercise 14.2. The signatures of the public functions in the Rational class are not changed, although the internal representation of a rational number is changed. This is a good illustration of the idea that the data fields of a class should be kept private so as to encapsulate the implementation of the class from the use of the class.

## 14.3 Operator Functions

Most of the operators in C++ can be defined as functions to perform desirable operations.

It is convenient to compare two string objects using an intuitive syntax like

```
string1 < string2
```

Can you compare two Rational objects using a similar syntax like the following?

```
r1 < r2
```

Yes. You can define a special function called the operator function in the class. The operator function is just like a regular function except that it must be named with keyword operator followed by the actual operator. For example, the following function header

```
bool operator<(const Rational& secondRational) const
```

defines the < operator function that returns true if this Rational object is less than secondRational. You can invoke the function using

```
r1.operator<(r2)
```

or simply

```
r1 < r2
```

To use this operator, you have to add the function header for operator< in the public section in Listing 14.1 Rational.h and implement the function in the Rational.cpp in Listing 14.3 as follows:

```cpp
bool Rational::operator<(const Rational& secondRational) const
{
  // compareTo is already defined Rational.h

  if (compareTo(secondRational) < 0)
    return true;
  else
    return false;
}
```
