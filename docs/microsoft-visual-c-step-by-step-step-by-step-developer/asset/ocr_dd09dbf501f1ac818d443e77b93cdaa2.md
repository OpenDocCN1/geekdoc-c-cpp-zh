3. In Solution Explorer, select the **ComplexNumbers** project.

4. On the **Project** menu, select **Add Class**.

5. In the Add New Item – ComplexNumbers dialog, in the **Name** box, type **Complex.cs**. Then select **Add**.

Visual Studio creates the `Complex` `struct` and opens the Complex.cs file in the Code and Text Editor window.

6. Add the automatic integer properties `Real` and `Imaginary` to the `Complex` `struct`, as shown in the code in bold that follows:

```
```csharp
struct Complex
{
    public int Real { get; set; }
    public int Imaginary { get; set; }
}
```
```

These properties will hold the real and imaginary components of a complex number.

7. Add the constructor shown here in bold to the `Complex` `struct`:

```
```csharp
struct Complex
{
    ...
    public Complex (int real, int imaginary)
    {
        this.Real = real;
        this.Imaginary = imaginary;
    }
}
```
```

This constructor takes two `int` parameters and uses them to populate the `Real` and `Imaginary` properties.

8. Override the ToString method as shown next in bold:

```
```csharp
struct Complex
{
    ...
    public override string ToString() => $"({this.Real} + {this.Imaginary}) ";
}
```
```

This method returns a string representing the complex number in the form (x + yi).

9. Add the overloaded + operator to the `Complex` `struct` as shown in bold in the code that follows:

```
```csharp
struct Complex
{
    ...
    public static Complex operator +(Complex lhs, Complex rhs) =>
        new Complex(lhs.Real + rhs.Real, lhs.Imaginary + rhs.Imaginary);
}
```
```