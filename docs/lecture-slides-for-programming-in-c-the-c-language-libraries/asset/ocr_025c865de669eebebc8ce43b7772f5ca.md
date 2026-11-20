+   - some considerations: access to private members; whether first operand has class type

```
class Complex { // Complex number type.
public:
Complex(double x, double y) : x_(x), y_(y) ()
double real() const { return x_;}
double imag() const { return y_;}
// Alternatively, overload as a member function.
// Complex operator+(double b) const
// {return Complex(real() + b, imag());}
private:
double x_; // The real part.
double y_; // The imaginary part.
};
// Overload as a nonmember function.
// (A member function could instead be used. See above.)
Complex operator+(const Complex& a, double b)
{return Complex(a.real() + b, a.imag());}
// This can only be accomplished with a nonmember function.
Complex operator+(double b, const Complex& a)
{return Complex(b + a.real(), a.imag());}
void myFunc() {
Complex a(1.0, 2.0);
Complex b(1.0, -2.0);
double r = 2.0;
Complex c = a + r; // could use nonmember or member function
// operator+(a, r) or a.operator+(r)
Complex d = r + a; // must use nonmember function
// operator+(r, a)
// since r.operator+(a) will not work
}
```