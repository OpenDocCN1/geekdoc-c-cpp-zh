
}
[AttributeUsage(AttributeTargets.Assembly)]
public class SupportsWhatsNewAttribute: Attribute
{
}

code snippet WhatsNewAttributes.cs

This code should be clear with reference to previous descriptions. Notice, however, that we have not bothered to supply set accessors to the Changes and dateModified properties. There is no need for these accessors because you are requiring these parameters to be set in the constructor as mandatory parameters. You need the get accessors so that you can read the values of these attributes.

## The VectorClass Assembly

Next, you need to use these attributes. To this end, you use a modified version of the earlier VectorsAcCollection sample. Note that you need to reference the WhatsNewAttributes library that you have just created. You also need to indicate the corresponding namespace with a using statement so that the compiler can recognize the attributes:

```
using System;
using System.Collections;
using System.Text;
using WhatsNewAttributes;

[assembly: SupportsWhatsNew]
```

In this code, you have also added the line that will mark the assembly itself with the SupportsWhatsNew attribute.

Now for the code for the Vector class. You are not making any major changes to this class; you only add a couple of LastModified attributes to mark out the work that you have done on this class in this chapter. Then Vector is defined as a class instead of a struct to simplify the code (of the next iteration of the sample) that displays the attributes. (In the VectorAcCollection sample, Vector is a struct, but its enumerator is a class. This means that the next iteration of the sample would have had to pick out both classes and structs when looking at the assembly, which would have made the example less straightforward.)

```
namespace VectorClass
{
    [LastModified("14 Feb 2010", "IEnumerable interface implemented" +
    "So Vector can now be treated as a collection")]
    [LastModified("10 Feb 2010", "IFormattable interface implemented" +
    "So Vector can now be treated as a format specifier N and VF")]
    class Vector : IFormattable, IComparable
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
    }
}
```

You also mark the contained VectorEnumerator class as new:

```
[LastModified("14 Feb 2010",
 "class created as part of collection support for Vector")]
 private class VectorEnumerator: IEnumerator
 { }
```

To compile this code from the command line, type the following:

```
csc /target:library /reference:WhatsNewAttributes.dll VectorClass.cs
```

That's as far as you can get with this example for now. You are unable to run anything yet because all you have are two libraries. You will develop the final part of the example, in which you look up and display these attributes, as soon as you have a look at how reflection works.

## USING REFLECTION

In this section, we take a closer look at the System.Type class, which lets you access information concerning the definition of any data type. We then discuss the System.Reflection.Assembly class, which you can use to access information about an assembly or to load that assembly into your program. Finally, you will combine the code in this section with the code in the previous section to complete the WhatIsNewAttributes sample.

## The System.Type Class

So far you have used the Type class only to hold the reference to a type as follows:

```
Type t = typeof(double);
```

Although previously referred to as a class, Type is an abstract base class. Whenever you instantiate a Type object, you are actually instantiating a class derived from Type. Type has one derived class corresponding to each actual data type, though in general the derived classes simply provide different overloads of the various Type methods and properties that return the correct data for the corresponding data type. They do not generally add new methods or properties. In general, there are three common ways to obtain a Type reference that refers to any given type:

- 1. You can use the C# typeof operator as in the preceding code. This operator takes the name of the type (not in quotation marks, however) as a parameter.
- 2. You can use the GetType() method, which all classes inherit from System.Object:
  ```
  double d = 10;
  Type t = d.GetType();
  ```
  GetType() is called against a variable, rather than taking the name of a type. Note, however, that the Type object returned is still associated with only that data type. It does not contain any information that relates to that instance of the type. The GetType() method can be useful if you have a reference to an object but are not sure what class that object is actually an instance of.
- 3. You can call the static method of the Type class, GetType():
  ```
  Type t = Type.GetType("System.Double");
  ```

Type is really the gateway to much of the reflection functionality. It implements a huge number of methods and properties — far too many to provide a comprehensive list here. However, the following subsections should give you some idea of the kinds of things you can do with the Type class. Note that the available properties are all read-only; you use Type to find out about the data type — you cannot use it to make any modifications to the type!

## Type Properties

You can split the properties implemented by Type into three categories. First, a number of properties retrieve the strings containing various names associated with the class, as shown in the following table.

| PROPERTY | RETURNS |
| :--- | :--- |
| Name | The name of the data type |
| FullName | The fully qualified name of the data type (including the namespace name) |
| Namespace | The name of the namespace in which the data type is defined |

Second, it is possible to retrieve references to further type objects that represent related classes, as shown in the following table.

| PROPERTY | RETURNS TYPE REFERENCE CORRESPONDING TO |
| :--- | :--- |
| BaseType | Immediate base type of this type |
| UnderlyingSystemType | The type that this type maps to in the .NET runtime (recall that certain .NET base types actually map to specific predefined types recognized by IL) |

A number of Boolean properties indicate whether this type is, for example, a class, an enum, and so on. These properties include IsAbstract, IsArray, IsClass, IsEnum, IsInterface, IsPointer, IsPrimitive (one of the predefined primitive data types), IsPublic, IsSealed, and IsValueType. For example, using primitive data types:

```
Type intType = typeof(int);
Console.WriteLine(intType.IsAbstract); // writes false
Console.WriteLine(intType.IsClass); // writes false
Console.WriteLine(intType.IsEnum); // writes false
Console.WriteLine(intType.IsPrimitive); // writes true
Console.WriteLine(intType.IsValueType); // writes true
```

Or using the Vector class:

```
Type vecType = typeof(Vector);
Console.WriteLine(vecType.IsAbstract); // writes false
Console.WriteLine(vecType.IsClass); // writes true
Console.WriteLine(vecType.IsEnum); // writes false
Console.WriteLine(vecType.IsPrimitive); // writes false
Console.WriteLine(vecType.IsValueType); // writes false
```

Finally, you can also retrieve a reference to the assembly that the type is defined in. This is returned as a reference to an instance of the System.Reflection.Assembly class, which is examined shortly:

```
Type t = typeof(Vector);
Assembly containingAssembly = new Assembly(t);
```

## Methods

Most of the methods of System.Type are used to obtain details of the members of the corresponding data type — the constructors, properties, methods, events, and so on. Quite a large number of methods exist, but they all follow the same pattern. For example, two methods retrieve details of the data type: GetMethod() and GetMethods(). GetMethod() returns a reference to a System.Reflection.MethodInfo object, which contains details of a method. GetMethod() returns an array of such references. The difference is that GetMethods() returns details of all the methods, whereas GetMethod() returns details of just one method with a specified parameter list. Both methods have overloads that take an extra parameter, a BindingFlags enumerated value that indicates which members should be returned — for example, whether to return public members, instance members, static members, and so on.

For example, the simplest overload of GetMethods() takes no parameters and returns details of all the public methods of the data type:

```
Type t = typeof(double);
MethodInfo[] methods = t.GetMethods();
foreach (MethodInfo nextMethod in methods)
{
    // etc.
}
```
