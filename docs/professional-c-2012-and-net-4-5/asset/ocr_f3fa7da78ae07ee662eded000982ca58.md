the entry point for the program. If there is more than one `Main()` method, the compiler returns an error message. For example, consider the following code called `DoubleMain.cs`:

```
using System;
namespace Wrox
{
    class Client
    {
        public static int Main()
        {
            MathExample.Main();
            return 0;
        }
    }
    class MathExample
    {
        static int Add(int x, int y)
        {
            return x + y;
        }
        public static int Main()
        {
            int i = Add[5,10];
            Console.WriteLine(i);
            return 0;
        }
    }
}
```

This contains two classes, both of which have a `Main()` method. If you try to compile this code in the usual way, you will get the following errors:

```
csc DoubleMain.cs
Microsoft (R) Visual C# 2010 Compiler version 4.0.20506.1
Copyright (C) Microsoft Corporation. All rights reserved.
DoubleMain.cs(7,25): error CS0017: Program
'DoubleMain.exe' has more than one entry point defined:
'Wrox.Client.Main()': compile with /main to specify the type that
contains the entry point.
DoubleMain.cs(21,25): error CS0017: Program
'DoubleMain.exe' has more than one entry point defined:
'Wrox.MathExample.Main()': compile with /main to specify the type that
contains the entry point.
```

However, you can explicitly tell the compiler which of these methods to use as the entry point for the program by using the `/main` switch, together with the full name (including namespace) of the class to which the `Main()` method belongs:

```
csc DoubleMain.cs /main:Wrox.MathExample
```

# ## Passing Arguments to Main()

The examples so far have shown only the `Main()` method without any parameters. However, when the program is invoked, you can get the CLR to pass any command-line arguments to the program by including a parameter. This parameter is a string array, traditionally called `args` (although C# will accept any name). The program can use this array to access any options passed through the command line when the program is started.

The following example, `ArgsExample.cs`, loops through the string array passed into the `Main()` method and writes the value of each option to the console window:

```
using System;
namespace Wrox
{
```