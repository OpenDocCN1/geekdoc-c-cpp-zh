# # Writing Conversion Operators

In the following exercise, you will add further operators to the Complex class. You will start by writing a pair of conversion operators that convert between the int type and the Complex type. Converting an int to a Complex object is always a safe process and never loses information (because an int is really just a Complex number without an imaginary element). So you will implement this as an implicit conversion operator. However, the converse is not true, to convert a Complex object into an int, you have to discard the imaginary element. So you will implement this conversion operator as explicit.

# ## Implement the conversion operators

+   1. Return to Visual Studio 2010 and display the Complex.cs file in the Code and Text Editor window. Add the constructor shown next in bold to the Complex class. This constructor takes a single int parameter which it uses to initialize the Real property. The imaginary property is set to 0.

```
class Complex
{
    ...
    public Complex(int real)
    {
        this.Real = real;
        this.Imaginary = 0;
    }
    ...
}
```

+   2. Add the following implicit conversion operator to the Complex class. This operator converts from an int to a Complex object by returning a new instance of the Complex class by using the constructor you created in the previous step.

```
class Complex
{
    ...
    public static implicit operator Complex(int from)
    {
        return new Complex(from);
    }
}
```