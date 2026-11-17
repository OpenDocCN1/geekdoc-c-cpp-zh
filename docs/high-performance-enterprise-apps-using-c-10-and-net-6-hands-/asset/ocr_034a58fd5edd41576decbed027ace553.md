much; now, imagine this program has a hundred different classes, each making use of the wrong data types, by using the correct data types might save hundreds of bytes!

# Conversion

Type conversion or casting happens when the value of one value of a data type is converted to another. When we convert, for example, numeric data types, C# does Automatic Type Conversion. If the two data types of values are not comparable, then an Explicit Type Conversion should happen; that is, they need to be converted explicitly.

An example of Implicit Type Conversion follows next:

```
using System;
namespace ImplicitCastingEx{
class CastImplicitly {
public static void Main(String []args)
{
int intAge = 43;
long lngAge = intAge; //This works because int is smaller
as long and fits nicely in it
float fltAge = lngAge; //Also works nicely as long and
fits nicely in float
Console.WriteLine("Int value " + intAge);
Console.WriteLine("Long value " + lngAge);
Console.WriteLine("Float value " + fltAge) ;
}
}
}
//Expected Output:
//Int value 78
//Long value 78
//Float value 78
```

An example of Explicit Type Conversion follows next:

```
using System;
namespace ExplicitCastingEx{
class CastImplicitly {
public static void Main(String []args)
```