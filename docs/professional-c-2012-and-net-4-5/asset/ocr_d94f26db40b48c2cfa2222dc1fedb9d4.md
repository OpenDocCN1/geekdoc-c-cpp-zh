```
[LastModified("10 Feb 2010", "IFormattable interface implemented " +
    "So Vector now responds to format specifiers N and VE")]
class Vector : IFormattable, IEnumeratable
{
    public double x, y, z;
    public Vector(double x, double y, double z)
    {
        this.x = x;
        this.y = y;
        this.z = z;
    }
[LastModified("10 Feb 2010",
    "Method added in order to provide formatting support")]
public string ToString(string format, IFormatProvider formatProvider)
{
    if (format == null)
        return ToString();
    }
```

You also mark the contained VectorEnumerator class as new:

```
[LastModified("14 Feb 2010",
    "class created as part of collection support for Vector")]
private class VectorEnumerator : IEnumerator
{
```

To compile this code from the command line, type the following:

```
csc /target:library /reference:WhatsNewAttributes.dll VectorClass.cs
```

That's as far as you can get with this example for now. You are unable to run anything yet because all you have are two libraries. After taking a look at reflection in the next section, you will develop the final part of the example, in which you look up and display these attributes.

# USING REFLECTION

In this section, you take a closer look at the System.Type class, which enables you to access information concerning the definition of any data type. You'll also look at the System.Reflection.Assembly class, which you can use to access information about an assembly or to load that assembly into your program. Finally, you will combine the code in this section with the code in the previous section to complete the WhatsNewAttributes example.

# The System.Type Class

So far you have used the Type class only to hold the reference to a type as follows:

```
Type t = typeof(double);
```

Although previously referred to as a class, Type is an abstract base class. Whenever you instantiate a Type object, you are actually instantiating a class derived from Type. Type has one derived class corresponding to each actual data type, though in general the derived classes simply provide different overloads of the various Type methods and properties that return the correct data for the corresponding data type. They do not typically add new methods or properties. In general, there are three common ways to obtain a Type reference that refers to any given Type.