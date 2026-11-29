+   - powr( x, NaN ) returns the NaN for x >= 0.
+   - powr( NaN, y ) returns the NaN.
+   - rint( -0.5 <= x < 0 ) returns -0.
+   - remquo(x, y, &quo) returns a NaN and 0 in quo if x is ±∞, or if y is 0 and the other argument is non-NaN or if either argument is a NaN.
+   - rootn( ±0, n ) is ±∞ for odd n < 0.
+   - rootn( ±0, n ) is +∞ for even n < 0.
+   - rootn( ±0, n ) is +0 for even n > 0.
+   - rootn( ±0, n ) is ±0 for odd n > 0.
+   - rootn( x, n ) returns a NaN for x < 0 and n is even.
+   - rootn( x, 0 ) returns a NaN.
+   - round( -0.5 < x < 0 ) returns -0.
+   - sinpi( ±0 ) returns ±0.
+   - sinpi( +n ) returns +0 for positive integers n.
+   - sinpi( -n ) returns -0 for negative integers n.
+   - sinpi( ±∞ ) returns a NaN.
+   - tanpi( ±0 ) returns ±0.
+   - tanpi( ±∞ ) returns a NaN.
+   - tanpi( n ) is copysign( 0.0, n ) for even integers n.
+   - tanpi( n ) is copysign( 0.0, -n ) for odd integers n.
+   - tanpi( n + 0.5 ) for even integer n is +∞ where n + 0.5 is representable.
+   - tanpi( n + 0.5 ) for odd integer n is -∞ where n + 0.5 is representable.
+   - trunc( -1 < x < 0 ) returns -0.

# ### 4.5.2. Changes to ISO/IEC 9899: TC2 Behavior

modf behaves as though implemented by:

```
```
gentype modf( gentype value, gentype *iptr )
{
    *iptr = trunc( value );
    return copysign( isinf( value ) ? 0.0 : value - *iptr, value );
}
```
```

rint always rounds according to round to nearest even rounding mode even if the caller is in some other rounding mode.