The problem is in identifying those small numbers. Is 1e-14 small? Is 10,000? The answer is that, given some matrix, 1e-14 might not be small because most of the values in the matrix are around 1e-14, and the small values are 1e-28, and given some other matrix, 10,000 might indeed be small because most of the elements are around 1e+18.

editzero() makes an attempt to determine what is small. editzero() leaves that determination to you. In editzero(Z, tol), you specify tol and elements for which |Zij| <= tol are set to zero.

Using editzero(Z, amt), however, you specify amt and then tol is calculated for you based on the size of the elements in Z and amt, using the formula

tol = amt * epsilon(average value of |Zij|)

epsilon() refers to machine precision, and epsilon(x) is the function that returns machine precision in units of x:

epsilon(x) = |x*epsilon(1)

where epsilon(1) is approximately 2.22e-16 on most computers; see [M-5] epsilon().

# Treatment of complex values

The formula

tol = amt * epsilon(average value of |Zij|)

is used for both real and complex values. For complex, |Zij| refers to the modulus (length) of the complex element.

However, rather than applying the reset rule

Zij = 0 if |Zij| <= |tol|

as is done when Z is real, the reset rules are

Re(Zij) = 0 if |Re(Zij)| <= |tol|
Im(Zij) = 0 if |Im(Zij)| <= |tol|

The first rule, applied even for complex, may seem more appealing, but the use of the second has the advantage of mapping numbers close to being purely real or purely imaginary to purely real or purely imaginary results.

# Recommendations

+   1. Minimal editing is performed by editzero(Z ,1). Values less than 2.22e-16 times the average would be set to zero.

+   2. It is often reasonable to code editzero(Z, 1000), which sets to zero values less than 2.22e-13 times the average.

+   3. For a given calculation, the amount of roundoff error that arises with complex matrices (matrices with nonzero imaginary part) is greater than the amount that arises with real matrices (matrices with zero imaginary part even if stored as complex). That is because, in addition to all the usual sources of roundoff error, multiplication of complex values involves the addition operator, which introduces additional roundoff error. Hence, whatever is the appropriate value of amt or tol with real matrices, it is larger for complex matrices.