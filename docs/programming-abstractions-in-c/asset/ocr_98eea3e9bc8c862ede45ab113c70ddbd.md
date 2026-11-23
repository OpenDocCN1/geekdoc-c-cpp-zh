# FIGURE 6-9 Interface for the Rational class (continued)

```
/*
 * Operator: <<
 *
 * Overloads the << operator so that it is able to display Rational values.
 */
std::ostream & operator<<(std::ostream & os, Rational rat);

/*
 * Operator: +
 * Usage: r1 + r2
 *
 * Overloads the + operator so that it performs addition on two
 * rational numbers.
 */
Rational operator+(Rational r1, Rational r2);

/*
 * Operator: -
 * Usage: r1 - r2
 *
 * Overloads the - operator so that it performs subtraction on two
 * rational numbers.
 */
Rational operator-(Rational r1, Rational r2);

/*
 * Operator: *
 * Usage: r1 * r2
 *
 * Overloads the * operator so that it performs multiplication on two
 * rational numbers.
 */
Rational operator*(Rational r1, Rational r2);

/*
 * Operator: /
 * Usage: r1 / r2
 *
 * Overloads the / operator so that it performs division on two
 * rational numbers.
 */
Rational operator/(Rational r1, Rational r2);

#endif
```