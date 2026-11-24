# Reserved Parameters

When using P/Invoke to call into Win32 libraries, you sometimes run into situations when you need to pass a NULL pointer to a Win32 function, as in the call to the CeRapiInvoke function to request block mode. To keep things simple, we overload the function and set parameter names to Reserved (or when there are several reserved parameters, ResN where N = 1, 2, 3, etc.). Set reserved values to 0.

be a managed-code DLL. It must instead be an unmanaged DLL, and the function you call must be a C or C++ function.

Whether you are an experienced C++ programmer or not, the Win32 declarations for exporting a DLL function contain elements that are specific to Windows programming. Here is how to declare an exported function named InvokeFunction for a device-side DLL so that the function gets accessed using a call to the CeRapiInvoke function in a desktop-side application.

```
// Win32 declaration for device-side DLL function
extern "C" HRESULT __declspec(dllexport)
InvokeFunction( DWORD cbinput, BYTE *pinput,
DWORD *pcbOutput, BYTE **ppOutput,
IRAPStream *pIRAPStream)
```

Even experienced C/C++ programmers (particularly those who are new to Win32 programming) might be puzzled by this function declaration. Here are details on what each part of this function declaration means.

+   - extern "C": Retain C-style function names. A C++ style function name gets "decorated" to support function overloading; we disable that feature with this declaration.
+   - HRESULT: This is the function return value, a COM "result code." The .NET approach to handling such values is to treat them as 32-bit integers (a C# int).
+   - __declspec(dllexport): This function is exported to make it visible outside the DLL. This is a comparable entry in the EXPORTS section of a module definition (.def) file is needed because DLL functions are private (and therefore hidden) by default in Windows.