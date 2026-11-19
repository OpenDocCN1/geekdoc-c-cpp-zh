```
```cpp
8 }
9
10 Rational::Rational(int numerator, int denominator)
11 {
12 int factor = gcd(numerator, denominator);
13 this->numerator = ((denominator > 0) ? 1 : -1) * numerator / factor;
14 this->denominator = abs(denominator) / factor;
15 }
16
17 int Rational::getNumerator() const
18 {
19 return numerator;
20 }
21
22 int Rational::getDenominator() const
23 {
24 return denominator;
25 }
26
27 // Find GCD of two numbers
28 int Rational::gcd(int n, int d)
29 {
30 int n1 = abs(n);
31 int n2 = abs(d);
32 int gcd = 1;
33
34 for (int k = 1; k <= n1 && k <= n2; k++)
35 {
36 if (n1 % k == 0 && n2 % k == 0)
37 gcd = k;
38 }
39
40 return gcd;
41 }
42
43 Rational Rational::add(const Rational& secondRational) const
44 {
45 int n = numerator * secondRational.getDenominator() +
46 denominator * secondRational.getNumerator();
47 int d = denominator * secondRational.getDenominator();
48 return Rational(n, d);
49 }
50
51 Rational Rational::subtract(const Rational& secondRational) const
52 {
53 int n = numerator * secondRational.getDenominator() -
54 denominator * secondRational.getNumerator();
55 int d = denominator * secondRational.getDenominator();
56 return Rational(n, d);
57 }
58
59 Rational Rational::multiply(const Rational& secondRational) const
60 {
61 int n = numerator * secondRational.getNumerator();
62 int d = denominator * secondRational.getDenominator();
63 return Rational(n, d);
64 }
65
66 Rational Rational::divide(const Rational& secondRational) const
```
```