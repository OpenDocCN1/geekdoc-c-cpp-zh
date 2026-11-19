```
constructor
initialize data fields

```cpp
8 }
9 Rational::Rational(int numerator, int denominator)
10 {
11    int factor = gcd(numerator, denominator);
12    this->numerator = ((denominator > 0) ? 1 : -1) * numerator / factor;
13    this->denominator = abs(denominator) / factor;
14 }
15
16 int Rational::getNumerator() const
17 {
18    return numerator;
19 }
20
21 int Rational::getDenominator() const
22 {
23    return denominator;
24 }
25
```
```

```
gcd

```cpp
27 // Find GCD of two numbers
28 int Rational::gcd(int n, int d)
29 {
30    int n1 = abs(n);
31    int n2 = abs(d);
32    int gcd = 1;
33    for (int k = 1; k <= n1 && k <= n2; k++)
34    {
35       if (n1 % k == 0 && n2 % k == 0)
36          gcd = k;
37    }
38    return gcd;
39 }
40
41
```
```

```
add
a/b + c/d = (ad+bc)/bd

```cpp
42
43 Rational Rational::add(const Rational& secondRational) const
44 {
45    int n = numerator * secondRational.getDenominator() +
46       denominator * secondRational.getNumerator();
47    int d = denominator * secondRational.getDenominator();
48    return Rational(n, d);
49 }
```
```

```
subtract
a/b - c/d = (ad-bc)/bd

```cpp
50
51 Rational Rational::subtract(const Rational& secondRational) const
52 {
53    int n = numerator * secondRational.getDenominator() -
54       denominator * secondRational.getNumerator();
55    int d = denominator * secondRational.getDenominator();
56    return Rational(n, d);
57 }
```
```

```
multiply
a/b x c/d = ac/bd

```cpp
58
59 Rational Rational::multiply(const Rational& secondRational) const
60 {
61    int n = numerator * secondRational.getNumerator();
62    int d = denominator * secondRational.getDenominator();
63    return Rational(n, d);
64 }
```
```

```
divide

```cpp
65
66 Rational Rational::divide(const Rational& secondRational) const
```
```