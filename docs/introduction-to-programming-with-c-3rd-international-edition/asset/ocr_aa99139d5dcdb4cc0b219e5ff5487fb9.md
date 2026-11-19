prefix ++, and prefix -- are defined to return a reference (lines 27–37). The stream extraction << and stream insertion >> operators are defined in lines 48–49. The nonmember functions for comparison operators (==, <, >, >=, <=, !=) and arithmetic operators (+, -, *, /) are defined in lines 57–69.

# LISTING 14.7 RationalWithOperators.h

```
1 #ifndef RATIONALWITHOPERATORS_H
2 #define RATIONALWITHOPERATORS_H
3
4 #include <string>
5 #include <iostream>
6 using namespace std;
7
8 class Rational
9 {
10 public:
11 Rational();
12 Rational(int numerator, int denominator);
13 int getNumerator() const;
14 int getDenominator() const;
15 Rational add(const Rational& secondRational) const;
16 Rational subtract(const Rational& secondRational) const;
17 Rational multiply(const Rational& secondRational) const;
18 Rational divide(const Rational& secondRational) const;
19 int compareTo(const Rational& secondRational) const;
20 bool equals(const Rational& secondRational) const;
21 int intValue() const;
22 double doubleValue() const;
23 string toString() const;
24 Rational(int numerator); // Suitable for type conversion
25
26 // Define function operators for augmented operators
27 Rational& operator+=(const Rational& secondRational);
28 Rational& operator-=(const Rational& secondRational);
29 Rational& operator*=(const Rational& secondRational);
30 Rational& operator/=(const Rational& secondRational);
31
32 // Define function operator []
33 int& operator[](int index);
34
35 // Define function operators for prefix ++ and --
36 Rational& operator++();
37 Rational& operator--();
38
39 // Define function operators for postfix ++ and --
40 Rational operator++(int dummy);
41 Rational operator--(int dummy);
42
43 // Define function operators for unary + and -
44 Rational operator+();
45 Rational operator-();
46
47 // Define the << and >> operators
48 friend ostream& operator<<(ostream& , const Rational&);
49 friend istream& operator>>(istream& , Rational&);
50
51 private:
52 int numerator;
```