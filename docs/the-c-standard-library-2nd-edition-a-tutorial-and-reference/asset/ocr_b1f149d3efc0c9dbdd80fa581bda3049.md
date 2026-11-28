```
std::complex<int> ci;
...
cd = ci; // OK
cd = cld; // OK
```

This problem also relates to polar(), conj(), and proj(). For example, the following notation works fine:

```
std::complex<float> c2(std::polar(4.2,0.75)); // OK
```

But the notation with the equal sign does not:

```
std::complex<float> c2 = std::polar(4.2,0.75); // ERROR
```

The reason for this is that the expression

```
std::polar(4.2,0.75)
```

creates a temporary complex<double>, and the implicit conversion from complex<double> to complex<float> is not defined.7

# Value Access

Table 17.6 shows the functions provided to access the attributes of complex numbers.

| Expression | Effect |
|---|---|
| real(c) | Returns the value of the real part (as a global function) |
| c.real() | Returns the value of the real part (as a member function) |
| c.real(1.7) | Assigns 1.7 as new real part (since C++11) |
| imag(c) | Returns the value of the imaginary part (as a global function) |
| c.imag() | Returns the value of the imaginary part (as a member function) |
| c.imag(1.7) | Assigns 1.7 as new imaginary part (since C++11) |
| abs(c) | Returns the absolute value of c (√(c.real()² + c.imag()²)) |
| norm(c) | Returns the squared absolute value of c (c.real()² + c.imag()²) |
| arg(c) | Returns the angle of the polar representation of c (φ) (equivalent to atan2(c.imag(), c.real()) as phase angle) |

Table 17.6. Operations for Value Access of Class complex<>

Note that before C++11, real() and imag() provided only read access to the real and the imaginary parts. Changing only the real part or only the imaginary part required assigning a new complex number. For example, the following statement set the imaginary part of c to 3.7:

```
std::complex<double> c;
...
c = std::complex<double>(c.real(),3.7); // since C++11: c.imag(3.7)
```

7 In general, the initialization syntax with = requires that an implicit type conversion is provided.