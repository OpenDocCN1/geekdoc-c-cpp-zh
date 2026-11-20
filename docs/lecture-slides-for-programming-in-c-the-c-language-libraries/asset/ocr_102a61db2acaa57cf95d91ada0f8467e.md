```
```cpp
#include <complex>

using Complex = std::complex<long double>;
// ERROR: parameter type should be reference to const
Complex square(Complex& z) {
    return z * z;
}

int main() {
    const Complex c1(1.0, 2.0);
    Complex c2(1.0, 2.0);
    Complex r1 = square(c1);
    // must bind parameter z to argument c1
    // Complex& z = c1;
    // convert from const Complex to Complex&
    // ERROR: must discard const from referee
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    // Complex& z = c2;
    // convert from Complex to Complex&
    // OK: constness of referee unchanged
}
```
```