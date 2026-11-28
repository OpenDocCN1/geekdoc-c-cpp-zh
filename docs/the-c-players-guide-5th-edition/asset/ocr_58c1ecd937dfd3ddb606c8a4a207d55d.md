This type is a constant value for the built-in types like `int`, `double`, and `bool`. The compiler will even replace `sizeof(int)` with a `4` when it compiles. For these situations, you can use `sizeof` anywhere in your code. This is a convenient tool if you forget how big something is:

```
Console.WriteLine(sizeof(double));
```

The main use of `sizeof` is in unsafe code to help you compute the size of more complex objects. For the non-built-in types, this can only be used in an unsafe context. `sizeof` is especially useful when dealing with complex structs because their sizes are not always obvious. For example, `sizeof(Long)` is 8 and `sizeof(bool)` is 1, but what is `sizeof(LongAndBool)`?

```
struct LongAndBool
{
    long a;
    bool b;
}
```

It is 16, not 9! The system may add padding bytes to the beginning, middle, and end of the struct. The CPU typically deals with blocks larger than a single byte (64 bits or 8 bytes on a 64-bit machine), and lining up data on those boundaries with padding makes it more efficient. The `sizeof` operator reveals the actual size of the struct.

C# does provide the tools to let you explicitly layout the members of a struct in memory for the rare cases when you need it.

# THE NINT AND NUINT TYPES

In C#, the basic integer types are always the same size. But in native code, sometimes, the size of an `int` depends on the hardware being used. An `int` might be 32 bits on a 32-bit machine and 64 bits on a 64-bit machine. To address this, you can use the `nint` (native int) or `nuint` (native uint) types. These are essentially integers that compile to different types depending on the hardware, which helps your C# code better align with the native code it is trying to call.

# CALLING NATIVE CODE WITH PLATFORM INVOCATION SERVICES

Platform Invocation Services, or P/Invoke for short, allows your managed C# code to directly call native (unmanaged, non-NET) code. It lets you call native code, including C and C++ libraries, as well as operating system calls. The managed world of C# and the unmanaged world are quite different from each other, which means conversion between the two and marshalling data across this boundary with P/Invoke can get complicated.

Here is a simple example. Let's say we have some C code that defines an `add` function that adds two integers together. In your C code, you would ensure this method is exported from your DLL (a topic for a C book, not a C# book). In your C# code, you could produce a wrapper around this function with the `extern` keyword and the `DllImport` attribute (Level 47):

```
public static class DllWrapper
{
    [DllImport("MyDll.dll", EntryPoint="add")]
    internal static extern int Add(int a, int b);
}
```