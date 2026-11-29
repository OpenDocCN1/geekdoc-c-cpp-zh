# 18.3.3 Conversions

To cope with assignments and initialization of complex variables with scalars, we need a conversion of a scalar (integer or floating-point number) to a complex. For example: complex b {3}; // should mean b.re=3, b.im=0

```
void comp(complex x)
{
x = 4;
// should mean x.re=4, x.im=0
// ...
}
```

We can achieve that by providing a constructor that takes a single argument. A constructor taking a single argument specifies a conversion from its argument type to the constructor’s type. For example:

```
class complex {
double re, im;
public:
complex(double r) :re{r}, im{0} { }
// build a complex from a double
// ...
};
```

The constructor specifies the traditional embedding of the real line in the complex plane.