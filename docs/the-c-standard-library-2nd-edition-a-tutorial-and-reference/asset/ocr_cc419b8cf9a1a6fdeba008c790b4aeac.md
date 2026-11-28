double to double — are not implicitly possible. See Section 17.2.3, page 930, for more information about the implications from this.

```
complex& complex::operator= (const complex& cmplx)
```

+   Assigns the value of complex cmplx.

+   Returns *this.

+   This function is provided as both a nontemplate and a template function (see Section 3.2, page 34, for an introduction to member templates). Thus, automatic type conversions of the element type are provided. (This is also the case for the specializations that are provided by the C++ standard library.)

```
complex& complex::operator += (const complex& cmplx)
complex& complex::operator -= (const complex& cmplx)
complex& complex::operator *= (const complex& cmplx)
complex& complex::operator /= (const complex& cmplx)
```

+   These operations add, subtract, multiply, and divide the value of cmplx to, from, by, and into *this, respectively, and store the result in *this.

+   They return *this.

+   These operations are provided as both a nontemplate and a template function (see Section 3.2, page 34, for an introduction to member templates). Thus, automatic type conversions of the element type are provided. (This is also the case for the specializations that are provided by the C++ standard library.)

Note that the assignment operators are the only functions that allow you to modify the value of an existing complex.

# Element Access

```
T complex::real () const
T real (const complex& cmplx)
T complex::imag () const
T imag (const complex& cmplx)
```

+   These functions return the real or the imaginary part, respectively.

+   Note that the return value is not a reference. Thus, you can't use these functions to modify the real or the imaginary parts. To change only the real part or only the imaginary part, you must assign a new complex number (see Section 17.2.3, page 931).

```
T complex::real (const T& re)
T complex::imag (const T& im)
```

+   These functions assign re or im as new real or imaginary part, respectively.

+   Available since C++11. Before C++11, to modify only the real part or only the imaginary part, you had to assign a new complex number (see Section 17.2.3, page 931).