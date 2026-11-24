# ## 9.1.3.1 CeRapiInit versus CeRapiInitEx

At first glance, the CeRapiInit function seems the simplest way to establish a RAPI connection. But this is a blocking function, so a call at the wrong time causes a thread to hang, keeping a program in memory when it was supposed to have ended. By contrast, CeRapiInitEx is a nonblocking function.

The CeRapiInitEx function notifies the caller that a connection has been established through a Win32 event (you can wrap a .NET event object around a Win32 event). This function accepts a pointer to a RAPIINIT structure for input, and it returns an HRESULT result code. Here are the C# declarations for the CeRapiInitEx function and the required RAPIINIT structure:

```
```csharp
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int CeRapiInitEx (ref RAPIINIT pRapiInit);
```
```

```
```csharp
[StructLayout(LayoutKind.Sequential, Pack=4)]
public struct RAPIINIT
{
    public int cbSize;
    public IntPtr hRapiInit;
    public int hrRapiInit;
};
```
```

# ## Handling Win32 HRESULT Values

Treat Win32 HRESULT values as int values to stay compatible with the Common Language Specification. Avoid an overflow in C# with the unchecked keyword as shown here:

```
```csharp
int E_FAIL = unchecked((int)0x80004005);
```
```

To call the CeRapiInitEx function, first allocate a RAPIINIT structure and set the cbSize member to the structure size. If you set the incorrect size, the CeRapiInitEx function returns an error (like many other Win32 functions). On return from the function call, the other two structure members hold return values. A Win32 event handle is returned in the location referenced by the second parameter, hRapiInit. After that event becomes signaled, hrRapiInit holds the initialization result code.

# ## 9.1.3.2 Shutdown with CeRapiUninit

After any call to a RAPI initialization function—whether or not a connection was established—you must call the CeRapiUninit function. The C# P/Invoke wrapper for this function is shown here: