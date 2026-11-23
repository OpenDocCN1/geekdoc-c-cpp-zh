You can compile this as usual using the command line. When you run the compiled executable, you can pass in arguments after the name of the program, as shown in this example:

```
ArgsExample /a /b /c
/a
/b
/c
```

# MORE ON COMPILING C# FILES

You have seen how to compile console applications using csc.exe, but what about other types of applications? Would you want to reference a class library? The full set of compilation options for the C# compiler is of course detailed in the MSDN documentation, but we list here the most important options.

To answer the first question, you can specify what type of file you want to create using the /target switch, often abbreviated as /t. You can be one of those shown in the following table.

| OPTION | OUTPUT |
|---|---|
| /t:exe | A console application (the default) |
| /t:library | A class library with a manifest |
| /t:module | A component without a manifest |
| /t:win exe | A Windows application (without a console window) |

If you want a nonexecutable file (such as a DLL) to be loadable by the .NET runtime, you must compile it as a library. If you compile a C# file as a module, no assembly will be created. Although modules cannot be loaded by the runtime, they can be compiled into another manifest using the /addmodule switch.

Another option we need to mention is /out. This allows you to specify the name of the output file produced by the compiler. If the /out option isn't specified, the compiler will base the name of the output file on the name of the input C# file, adding an extension according to the target type (for example, .exe for a Windows or console application or .dll for a class library). Note that the /out and /t, or /target, options must precede the name of the file you want to compile.

If you want to reference types in assemblies that aren't referenced by default, you can use the /reference or /r switch, together with the path and filename of the assembly. The following example demonstrates how you can compile a class library and then reference that library in another assembly. It consists of two files:

+   - The class library
+   - A console application, which will call a class in the library

The first file is called MathLibrary.cs and contains the code for your DLL. To keep things simple, it contains just one (public) class, MathLib, with a single method that adds two ints:

```
namespace Wrox
{
    public class MathLib
    {
        public int Add(int x, int y)
        {
            return x + y;
        }
    }
}
```