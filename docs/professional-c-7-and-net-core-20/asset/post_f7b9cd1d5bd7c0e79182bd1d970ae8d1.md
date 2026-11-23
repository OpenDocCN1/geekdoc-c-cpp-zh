

```
public string Comment { get; set; }
private string _fieldName;
public FieldNameAttribute(string fieldName)
{
    _fieldName = fieldName;
}
//...
```

## Custom Attribute Example: WhatsNewAttributes

In this section you start developing the example mentioned at the beginning of the chapter. WhatsNewAttributes provides for an attribute that indicates when a program element was last modified. This is a more ambitious code example than many of the others in that it consists of three separate assemblies:

- WhatsNewAttributes—Contains the definitions of the attributes
- VectorClass—Contains the code to which the attributes have been applied
- LookUpWhatsNew—Contains the project that displays details about items that have changed

Of these, only the LookUpWhatsNew assembly is a console application of the type that you have used up until now. The remaining two assemblies are libraries—they each contain class definitions but no program entry point.

## The WhatsNewAttributes Library

This section starts with the core WhatsNewAttributes .NET Standard library. The source code is contained in the file WhatsNewAttributes.cs, which is located in the WhatsNewAttributes project of the WhatsNewAttributes solution in the example code for this chapter.

The WhatsNewAttributes.cs file defines two attribute classes, LastModifiedAttribute and SupportsWhatsNewAttribute. You use the attribute LastModifiedAttribute to mark when an item was last modified. It takes two mandatory parameters (parameters that are passed to the constructor): the date of the modification and a string containing a description of the changes. One optional parameter named issues (for which a public property exists) can be used to describe any outstanding issues for the item.

In practice, you would probably want this attribute to apply to anything. To keep the code simple, its usage is limited here to classes, methods, and constructors. You allow it to be applied more than once to the same item (AllowMultiple=true), because an item might be modified more than once, and each modification has to be marked with a separate attribute instance.

SupportsWhatsNew is a smaller class representing an attribute that doesn’t take any parameters. The purpose of this assembly attribute is to mark an assembly for which you are maintaining documentation via the LastModifiedAttribute. This way, the program that examines this assembly later knows that the assembly it is reading is one on which you are actually using your automated documentation process. Here is the complete source code for this part of the example (code file WhatsNewAttributes/WhatsNewAttributes.cs):

```
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method |
    AttributeTargets.Constructor, AllowMultiple=true, Inherited=false)]
public class LastModifiedAttribute : Attribute
{
    private readonly DateTime _dateModified;
    private readonly string _changes;
    public LastModifiedAttribute(string dateModified, string changes)
    {
        _dateModified = DateTime.Parse(dateModified);
        _changes = changes;
    }
    public DateTime DateModified => _dateModified;
    public string Changes => _changes;
    public string Issues { get; set; }
}

[AttributeUsage(AttributeTargets.Assembly)]
public class SupportsWhatsNewAttribute : Attribute
{
}
```

Based on what has been discussed, this code should be fairly clear. Notice, however, that the properties DateModified and Changes are read-only. Using the expression syntax, the compiler creates get accessors. There is no need for set accessors because you are requiring these parameters to be set in the constructor as mandatory parameters. You need the get accessors so that you can read the values of these attributes.

## The VectorClass Library

The VectorClass .NET Standard library references the WhatsNewAttributes library. After adding the using declarations, the global assembly attribute marks the assembly to support the WhatsNew attributes (code file VectorClass/Vector.cs):

```
[assembly: SupportsWhatsNew()]
```

The sample code for VectorClass makes use of the following namespaces:

- System
- System.Collections
- System.Collections.Generic
- WhatsNewAttributes

Now for the code for the Vector class. Some LastModified attributes are added to the class to mark changes:

```
[LastModified("19 Jul 2017", "updated for C# 7 and .NET Core 2")]
[LastModified("6 Jun 2015", "updated for C# 6 and .NET Core 1")]
[LastModified("14 Jul 2010", "IEnumerable interface implemented: " +
    "Vector can be treated as a collection")]
[LastModified("10 Feb 2010", "IFormattable interface implemented " +
    "Vector accepts N and V format specifiers")]
public class Vector : IFormattable, IEnumerable<double>
{
    public Vector(double x, double y, double z)
    {
        X = x;
        Y = y;
        Z = z;
    }
    [LastModified("19 Jul 2017", "Reduced the number of code lines")]
    public Vector(Vector vector)
        : this(vector.X, vector.Y, vector.Z) { }
    public double X { get; }
    public double Y { get; }
    public double Z { get; }
    public string ToString(string format, IFormatProvider formatProvider)
    {
        //...
```

You also mark the contained VectorEnumerator class:

```
[LastModified("6 Jun 2015",
"Changed to implement the generic interface IEnumerator<T>")]
[LastModified("14 Feb 2010",
"class created as part of collection support for Vector")]
private class VectorEnumerator : IEnumerator<double>
{
```

The version number for the library is defined in the csproj project file (project file VectorClass/VectorClass.csproj):

```
<PropertyGroup>
<TargetFramework>netstandard2.0</TargetFramework>
<Version>1.0.*</Version>
</PropertyGroup>
```

That's as far as you can get with this example for now. You are unable to run anything yet because all you have are two libraries. After taking a look at reflection in the next section, you will develop the final part of the example, in which you look up and display these attributes.

## USING REFLECTION

In this section, you take a closer look at the System.Type class, which enables you to access information concerning the definition of any data type. You also look at the System.Reflection.Assembly class, which you can use to access information about an assembly or to load that assembly into your program. Finally, you combine the code in this section with the code in the previous section to complete the WhatsNewAttributes example.

## The System.Type Class

So far you have used the Type class only to hold the reference to a type as follows:

```
Type t = typeof(double);
```

Although previously referred to as a class, Type is an abstract base class. Whenever you instantiate a Type object, you are actually instantiating a class derived from Type. Type has one derived class corresponding to each actual data type, though in general the derived classes simply provide different overloads of the various Type methods and properties that return the correct data for the corresponding data type. They do not typically add new methods or properties. In general, there are three common ways to obtain a Type reference that refers to any given type.

- You can use the C# typeof operator as shown in the preceding code. This operator takes the name of the type (not in quotation marks, however) as a parameter.

- You can use the GetType method, which all classes inherit from System.Object:

```
double d = 10;
Type t = d.GetType();
```

GetType is called against a variable, rather than taking the name of a type. Note, however, that the Type object returned is still associated with only that data type. It does not contain any information that relates to that instance of the type. The GetType method can be useful if you have a reference to an object but you are not sure what class that object is actually an instance of.

- You can call the static method of the Type class, GetType:

```
Type t = Type.GetType("System.Double");
```

Type is really the gateway to much of the reflection functionality. It implements a huge number of methods and properties—far too many to provide a comprehensive list here. However, the following subsections should give you a good idea of the kinds of things you can do with the Type class. Note

