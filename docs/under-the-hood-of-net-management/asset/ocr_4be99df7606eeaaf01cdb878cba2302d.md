When you call unmanaged methods that expect or return a bool, you should use int instead, and when you call unmanaged methods that expect or return a pointer (*), you should use IntPtr instead. This will limit the scope of “unsafe” operations.

Interoperability issues aside, there are potentially significant memory issues to pay attention to. It is common to have to allocate unmanaged memory to be referenced and manipulated by the target of your DLL call. Naturally, this unmanaged memory is outside the oversight of the GC, and so it is up to the humble developer to limit its scope and ensure that the memory is released appropriately.

This sounds like a great place for the disposable pattern that we have previously discussed but, without some clever reworking on your part, this will not work as expected. For starters, there is no single object that would need to implement the IDisposable interface. We don’t need to dispose of the Marshal class, but rather the memory allocated by this class. While you could create a memory wrapper and have it host the allocated memory and implement the IDisposable interface, you can also easily revert to a basic try-catch-finally block, as shown in Listing 6.9.

```
var size = 32 * Marshal.SizeOf<new byte>());
var allocatedMemory = IntPtr.Zero;
var stringPointer = IntPtr.Zero;
try
{
    allocatedMemory = Marshal.AllocHGlobal(size);
    stringPointer =
    Marshal.StringToHGlobalAnsi(stringValue);
    // Make your dll method calls
}
catch
{
    // log the exception as needed
    throw;
}
finally
{
    if (allocatedMemory != IntPtr.Zero)
    Marshal.FreeHGlobal(allocatedMemory);
}
```