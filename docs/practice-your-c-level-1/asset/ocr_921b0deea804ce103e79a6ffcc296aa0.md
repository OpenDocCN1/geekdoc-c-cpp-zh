```
Console.ReadKey();
 }
}
}
```

21. Write a program which initializes a short variable named shortDefault to the default value for a short and prints the variable out to the console.

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 short shortDefault = default(short);
 Console.WriteLine("The default value of a short = {0}.", shortDefault);
 Console.ReadKey();
 }
 }
}
```

# ushort

22. What is the number range supported by an unsigned short integer (ushort)? 0 to 65,535 This is the range 0 to 2^16 - 1

23. How many bytes are used to represent an unsigned short integer (ushort)? 2 bytes, just like a short, however the 2 bytes represent a different range of numbers to what a short represents.

24. Write a program which initializes a ushort variable named firstUShort to the value 64,000 and then prints the variable out to the console.

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 ushort firstUShort = 64000;
 Console.WriteLine("The value of firstUShort={0}.", firstUShort);
 Console.ReadKey();
 }
 }
}
```

25. Write a program which initializes a ushort variable named ushortDefault to the default value for unsigned short integers and then prints the variable out to the console.

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 ushort ushortDefault = default(ushort);
 Console.WriteLine("The default of a ushort={0}.", ushortDefault);
 Console.ReadKey();
 }
 }
}
```

# long

26. State the range of values that the type -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807