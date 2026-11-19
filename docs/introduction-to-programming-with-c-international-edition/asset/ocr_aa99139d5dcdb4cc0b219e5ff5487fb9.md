prefix ++, and prefix -- are defined to return a reference (lines 27–37). The stream extraction << and stream insertion >> operators are defined in lines 48–49. The nonmember functions for comparison operators (==, <, >, >=, <=, !=) and arithmetic operators (+, -, *, /) are defined in lines 57–69.

# LISTING 14.7 RationalWithOperators.h

```
```cpp
#ifndef RATIONALWITHOPERATORS_H
#define RATIONALWITHOPERATORS_H
#include <string>
#include <iostream>
using namespace std;

class Rational
{
public:
    Rational();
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

    Rational(int numerator); // Suitable for type conversion

    // Define function operators for augmented operators
    Rational& operator+=(const Rational& secondRational);
    Rational& operator-=(const Rational& secondRational);
    Rational& operator*=(const Rational& secondRational);
    Rational& operator/=(const Rational& secondRational);

    // Define function operator []
    int& operator[](int index);

    // Define function operators for prefix ++ and --
    Rational& operator++();
    Rational& operator--();

    // Define function operators for postfix ++ and --
    Rational operator++(int dummy);
    Rational operator--(int dummy);

    // Define function operators for unary + and -
    Rational operator+();
    Rational operator-();

    // Define the << and >> operators
    friend ostream& operator<<(ostream& , const Rational&);
    friend istream& operator>>(istream& , Rational&);

private:
    int numerator;
```
```