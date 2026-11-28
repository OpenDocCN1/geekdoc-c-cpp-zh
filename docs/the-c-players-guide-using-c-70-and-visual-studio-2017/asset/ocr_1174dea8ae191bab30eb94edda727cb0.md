With this declaration, the struct itself will contain the data for the array, rather than a reference to data that lives elsewhere. This means that the size of this version of `S` will now be 48 bytes instead of 12: 4 for `Value1`, 4 for `Value2`, and then 4 * 10 = 40 for `MoreValues`.

A struct must be marked with the `unsafe` keyword in order to use fixed size arrays in it.

It is important to point out that the runtime does not perform any sort of index bounds checking on these. If you created an instance of `S`, you could access `MoreValues[33]` and access some other arbitrary memory location beyond the array, which is a dangerous toy to be playing with. (Which is why it can only appear in an `unsafe` context).

# Calling Native Code with Platform Invocation Services

Platform Invocation Services, or `P/Invoke` for short, allows your managed C# code to call native code directly. This is powerful because there is a lot of native code out there that you can utilize, including native C or C++ libraries, operating system calls, or your own C++ code.

The managed C# world and the unmanaged world are quite different from each other. Conversions between managed references and unmanaged pointers and the nuances of marshalling the data across this boundary, means `P/Invoke` can get complicated.

A simple example is in order here. Let's assume that you have some C++ code that defines an `add` method to add two integers together. In your C++ code, you would make sure this method is exported from your DLL (a C++ topic for a different book). In your C# code, you would then be able to import this `add` method using the `DllImport` attribute and the `extern` keyword:

```
public static class DllWrapper
{
    [DllImport("MyDll.dll", EntryPoint="add")]
    static extern int Add(int a, int b);
}
```

When you use the `extern` keyword, you do not provide a body for the method. That is because the actual code for it is defined externally, in your native code library.

Additionally, all `extern` methods must also be `static`.

The `DllImport` attribute tells the compiler that it needs to transform calls to this method into a `P/Invoke` call. This attribute specifies the information needed to perform the correct `P/Invoke` call. At a minimum, the name of the DLL (`MyDll.dll`) must be included. The `EntryPoint` (function name) must also be included if the two don't share the exact same name. `DllImport` has some additional properties not shown here, which can be used to manage the nuances of calling the native code.

With this setup, calls to `DllWrapper.Add(3, 4)` will now jump over to the unmanaged DLL library and invoke the native `add` method, and return with the computed result.

This is a trivial example of calling native code, and real examples can get much more complicated. In particular, getting the signatures right and configuring the `DllImport` attribute properties correctly can be a huge headache. The website `http://www.pinvoke.net` can be very helpful in getting this just right.