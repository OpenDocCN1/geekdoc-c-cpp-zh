the implementation of the overloaded operator to understand what is happening.

This is the most important criteria to keep in mind when deciding whether to overload an operator for a specific type or not. You should only do it when this will contribute to the readability and comprehension of the code. If there is no existing or agreed upon meaning for an operator in the context of a type, it's a better idea to stick with ordinary methods which can better express their meaning through their name.

The ComplexNumber type from the above example could be implemented as follows:

```
public struct ComplexNumber
{
    public double Real { get; set; }
    public double Imaginary { get; set; }

    public ComplexNumber(double real, double imaginary)
    {
        Real = real;
        Imaginary = imaginary;
    }
}
```

The static method for adding two complex numbers adds the values for each component separately:

+   * the real components of both numbers and
+   * the imaginary components of both numbers.

```
public static ComplexNumber Add(ComplexNumber complex1,
    ComplexNumber complex2)
{
    var real = complex1.Real + complex2.Real;
    var imaginary = complex1.Imaginary + complex2.Imaginary;
    return new ComplexNumber(real, imaginary);
}
```

To overload the + operator instead, only the signature of the method needs to change: