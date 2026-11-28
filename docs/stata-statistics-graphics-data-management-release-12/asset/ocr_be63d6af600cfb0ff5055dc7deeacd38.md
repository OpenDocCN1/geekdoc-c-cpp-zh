tan(z), z complex, returns the complex tangent of z, mathematically defined as sin(z)/cos(z).

asin(Z), acos(Z), and atan(Z) return the appropriate inverse trigonometric functions. Returned results are in radians. All return real if the argument is real and complex if the argument is complex.

asin(x), x real, returns arcsine in the range [-π/2, π/2]. If x < -1 or x > 1, missing (.) is returned.

asin(z), z complex, returns the complex arcsine, mathematically defined as -i * ln(i * z + sqrt(1 - z * z)). Re(asin()) is chosen to be in the interval [-π/2, π/2].

acos(x), x real, returns arccosine in the range [0, π]. If x < -1 or x > 1, missing (.) is returned.

acos(z), z complex, returns the complex arccosine, mathematically defined as i * ln(z + sqrt(z * z - 1)). Re(acos()) is chosen to be in the interval [0, π].

atan(x), x real, returns arctangent in the range (-π/2, π/2).

atan(z), z complex, returns the complex arctangent, mathematically defined as ln((1 + i * z) / (1 - i * z)) / (2i). Re(atan())) is chosen to be in the interval [0, π].

atan2(Y, X) returns the radian value in the range [-π, π] of the angle of the vector determined by (X,Y). The result being in the range [-π, π] for quadrants 1 and 2 and [0, -π] for quadrants 4 and 3. X and Y must be real. atan2(X, Y) is equivalent to arg(C(X, Y)).

arg(Z) returns the arctangent of Im(Z)/Re(Z) in the correct quadrant, the result being in the range (-π, π]. [0, π] in quadrants 1 and 2 and [0, -π] in quadrants 4 and 3. arg(Z) is equivalent to atan2(Re(Z), Im(Z)).

sinh(Z), cosh(Z), and tanh(Z) return the hyperbolic sine, cosine, and tangent, respectively. The returned value is real if the argument is real and complex if the argument is complex.

sinh(x), x real, returns the inverse hyperbolic sine of x, mathematically defined as {exp(x) - exp(-x)}/2.

cosh(x), x real, returns the inverse hyperbolic cosine of x, mathematically defined as {exp(x) + exp(-x)}/2.

tanh(x), x real, returns the inverse hyperbolic tangent of x, mathematically defined as sinh(x)/cosh(x).

tanh(z), z complex, returns the complex hyperbolic tangent of z, mathematically defined as sinh(z)/cosh(z).

asinh(Z), acosh(Z), and atanh(Z) return the inverse hyperbolic sine, cosine, and tangent, respectively. The returned value is real if the argument is real and complex if the argument is complex.

asinh(x), x real, returns the inverse hyperbolic sine.