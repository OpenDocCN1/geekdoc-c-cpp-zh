```
{ return; }
// neither denominator nor numerator is zero
number->num /= common_divisor;
number->den /= common_divisor;
if ((number->den) < 0)
{
    number->den = - number->den;
    number->num = - number->num;
}
}
static void rational_internal_init(Rational *number,
long num, long den)
{
    number->num = num;
    number->den = den;
    if (den == 0)
    {
        number -> valid = false;
        return;
    }
    else
    { number -> valid = true; }
    reduce_fraction(number);
}
void rational_init(Rational *number, long num, long den)
{
    rational_internal_init(number, num, den);
}
void rational_from_rational(Rational *dest, const Rational *src)
{
    rational_internal_init(dest, src->num, src->den);
}
void rational_from_long(Rational *number, long den)
{
    rational_internal_init(number, den, 1L);
}
```

A static function rational_internal_init is used by the three functions for creating a Rational object. This static function checks whether the denominator is zero and decides whether this Rational object is valid. If the denominator is zero, this is not a valid rational number. The rational_internal_init function will ensure that the rational number is represented as a reduced fraction. The function calls reduce_fraction() and it finds the greatest common divisor (GCD) of the numerator and the denominator.

```
static long long gcd(long a, long b)
{
    if ((a == 0) && (b == 0))
    { return 0; }
    if (b == 0)
    { return labs(a); }
```