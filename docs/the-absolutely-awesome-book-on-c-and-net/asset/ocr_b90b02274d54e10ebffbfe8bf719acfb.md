```
public static ComplexNumber operator +(ComplexNumber complex1,
ComplexNumber complex2)
{
    var real = complex1.Real + complex2.Real;
    var imaginary = complex1.Imaginary + complex2.Imaginary;
    return new ComplexNumber(real, imaginary);
}
```

Operator overloads are in fact static methods inside the type for which they are defined. The only difference from a regular static method is that instead of the method name (e.g.Add), the operator keyword is used, followed by the operator to overload (e.g. operator + in the above example).

Only the first parameter of the operator overload method must match the type for which it is defined. The second parameter can be of a different type. For a complex number, adding a real number of type double could be supported as well:

```
public static ComplexNumber operator +(ComplexNumber complex,
double real)
{
    return new ComplexNumber(complex.Real + real, complex.Imaginary);
}
```

```
var complex1 = new ComplexNumber(2, 1);
var complex = complex1 + 5; // 7+i
```

Unary operators can be overloaded as well. In such a case, the overload method only has a single parameter:

```
public static ComplexNumber operator -(ComplexNumber complex)
{
    return new ComplexNumber(-complex.Real, -complex.Imaginary);
}
```

```
var complex1 = new ComplexNumber(2, 1);
var complex = -complex1; // -2-i
```

C# does not support overloading of all operators. Only a subset of them can be overloaded directly using a static overload method as in the above examples: