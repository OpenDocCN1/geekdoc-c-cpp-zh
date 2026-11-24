
## 9.4 Loading Programs and DLLs

```
private void
DetectCallback(object sender, System.EventArgs e)
{
    INVOKE_CONNECT it = this.m_rapidIt.Reason;
    switch(it)
    {
        case INVOKE_CONNECT.START:
            this.cmdConnect_Click(this, new EventArgs());
            this.txtStartDir.Text = @"\\";
            this.chkSubs.Checked = true;
            this.cmdFind_Click(this, new EventArgs());
            break;
        case INVOKE_CONNECT.STOP:
            this.cmdDisconnect_Click(this, new EventArgs());
            break;
    }
}
```

When a connection is detected, we simulate the actions a user would perform for a manual connection: Click on the Connect button, fill in the search criteria, then click on the Find button. When a disconnect event is received, we once again simulate the user action, which is to click on the Disconnect button.

Most of the discussion in this chapter has been about using RAPI functions to access the various parts of a device’s object store. In this section, we look at starting programs running and also at loading DLLs. You can run any type of program, including Win32 programs and .NET Compact Framework programs. When it comes to loading DLLs, you can load only Win32 DLLs. The reason is that RAPI calls into DLLs at exported functions, and .NET Compact Framework libraries cannot export functions.

Of course, you can access programs and DLLs that are already present in the Windows CE file system. The really interesting scenario, however, involves downloading a program or a DLL to a device and starting it up. For that to work for Win32 executables, you must know what CPU is present on the target system. We are going to spend some time looking at how to retrieve device-side information to know what CPU is present before you download a program.

The requirements for running .NET Compact Framework programs are different. You do not need to know what CPU is present because .NET Compact Framework programs are portable between different CPUs.

Before you download and run a .NET Compact Framework program, however, you want to be sure that the .NET Compact Framework itself is present on a system. We will show one way to accomplish that.

### 9.4.1 Running Device-Side Programs

You start a program running by calling the CeCreateProcess function. You can call this function by using either of two P/Invoke wrappers, as shown here:

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeCreateProcess (string lpApplicationName,
string lpCommandLine, int Res1, int Res2, int Res3,
int dwCreationFlags, int Res4, int Res5, int Res6,
ref PROCESS_INFORMATION lpProcessInformation);
```

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeCreateProcess (string lpApplicationName, int Zero,
int Res1, int Res2, int Res3, int dwCreationFlags, int Res4,
int Res5, int Res6,
ref PROCESS_INFORMATION lpProcessInformation);
```

We define two wrappers to give you a choice of providing arguments for the program or not. The first and last parameters for both wrappers are the most important ones—the rest can be set to some form of zero (either 0 or string.Empty). The first parameter is the fully qualified path of the program. If a program is not in the \windows directory, you must specify the full path because Windows CE does not have a PATH environment variable as desktop Windows has.

The last parameter is a pointer to a PROCESS_INFORMATION structure, whose P/Invoke definition is as follows:

```
[StructLayout(LayoutKind.Sequential, Pack=4)]
public struct PROCESS_INFORMATION
{
public IntPtr hProcess;
public IntPtr hThread;
public int dwProcessId;
public int dwThreadId;
};
```

Here is how to run the calculator program, calc.exe, using this data structure and the CeCreateProcess function:

```
string strProg = @"windows\calc.exe";
Rapi.PROCESS_INFORMATION pi = new Rapi.PROCESS_INFORMATION();
Rapi.CeCreateProcess(strProg, 0, 0, 0, 0, 0, 0, 0, ref pi);
Rapi.CeCloseHandle(pi.hProcess);
Rapi.CeCloseHandle(pi.hThread);
```

Notice that we close the handles to the create process and thread after starting the program. Closing the handles does not cause the running program to terminate but only releases the connection we have to that program. Doing so allows Windows CE to clean up properly after the process has terminated.

### 9.4.2 Loading Device-Side DLLs

Call the CeRapiInvoke function from your desktop program to load a device-side DLL and call an entry point in that DLL. The two P/Invoke wrappers for this function are shown here:

```
// Block mode - Set ppIRAPIStream to zero.
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int
CeRapiInvoke(string pDllPath, string pFunctionName, int cbInput,
IntPtr pInput, ref int pcOutput, ref IntPtr ppOutput,
int Res, int dwReserved);
// Stream mode - Set ppIRAPIStream to valid IRAPIStream interface.
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int
CeRapiInvoke(string pDllPath, string pFunctionName, int cbInput,
IntPtr pInput, int Res, int Res2,
ref IRAPIStream ppIRAPIStream, int dwReserved);
```

This function has two overloads because it has two modes: block and stream. You can tell what mode is selected by looking at the next to last parameter (Res1), which is 0 for block mode or a valid COM interface pointer for stream mode. The first function overload supports block mode because it lets you set this key parameter to 0. The second function overload is for stream mode, for which the ppIRAPIStream value must be a valid IRAPIStream interface pointer.

Whichever of the two modes you select, when you call the CeRapiInvoke function, it loads the requested DLL and calls the function you name. Version 1.0 of the .NET Compact Framework does not let you create a DLL that exports C-callable functions. The target DLL, then, cannot

### Reserved Parameters

When using P/Invoke to call into Win32 libraries, you sometimes run into situations when you need to pass a NULL pointer to a Win32 function, as in the call to the CeRapiInvoke function to request block mode. To keep things simple, we overload the function and set parameter names to Reserved (or when there are several reserved parameters, ResN where N = 1, 2, 3, etc.). Set reserved values to 0.

be a managed-code DLL. It must instead be an unmanaged DLL, and the function you call must be a C or C++ function.

Whether you are an experienced C++ programmer or not, the Win32 declarations for exporting a DLL function contain elements that are specific to Windows programming. Here is how to declare an exported function named InvokeFunction for a device-side DLL so that the function gets accessed using a call to the CeRapiInvoke function in a desktop-side application.

```
// Win32 declaration for device-side DLL function
extern "C" HRESULT __declspec(dllexport)
InvokeFunction( DWORD cbInput, BYTE *pInput,
DWORD *pcbOutput, BYTE **ppOutput,
IRAPIStream *pIRAPIStream)
```

Even experienced C/C++ programmers (particularly those who are new to Win32 programming) might be puzzled by this function declaration. Here are details on what each part of this function declaration means.

- extern "C": Retain C-style function names. A C++ style function name gets "decorated" to support function overloading; we disable that feature with this declaration.
- HRESULT: This is the function return value, a COM "result code." The .NET approach to handling such values is to treat them as 32-bit integers (a C# int).
- __declspec(dllexport): This function is exported to make it visible outside the DLL. This is a comparable entry in the EXPORTS section of a module definition (.def) file is needed because DLL functions are private (and therefore hidden) by default in Windows.
- InvokeFunction: This is the name of our function. You can choose any name you like, and you must pass this same function name in the call to the CeRapiInvoke function as the pFunctionName parameter.

The five parameters to the device-side function map directly to five of the eight parameters that get passed to the CeRapiInvoke function. How these parameters are interpreted depends on whether the call is being made in block mode or in stream mode. The final parameter, pRAPIStream, is NULL for block mode and other than NULL for stream mode.

In block mode, the first two parameters refer to data being sent to the device: cbInput says how many bytes are in the buffer of data pointed to by pInput. The next two parameters are used to send data back to the desktop: pcbOutput refers to a buffer for how many bytes are being sent back, and ppOutput retrieves a pointer to the buffer holding the return data.

In stream mode (i.e., when pRAPIStream is not null), pRAPIStream is a valid pointer to an IRAPIStream interface. Stream mode provides an open data pipe, driven by the device-based DLL. This interface contains 14 member functions; the most noteworthy are the Read and Write member functions. With these two functions, the device-side DLL can exchange data with the calling desktop application.

For example, Listing 9.14 shows a DLL function that accepts a Unicode string and converts it to uppercase letters before sending it back to the caller. There are, of course, easier ways to convert a string to uppercase. When you get this function to work, you know that your device-side DLL is functioning properly. This function was taken from the SimpleBlockModeInvoke sample program (available online with the rest of the book's source code, with the other C++ source projects in the CPP directory tree).

### Listing 9.14: UpperCaseInvoke, a Device-Side Win32 Function

```
// ------------------------------------------------
// UpperCaseInvoke -- Win32 device-side function
// ------------------------------------------------
extern "C" HRESULT __declspec(dllexport)
UpperCaseInvoke( DWORD cbInput, BYTE *pInput,
DWORD *pcbOutput, BYTE **ppOutput,
IRAPIStream *pRAPIStream )
{
// Init output values
*pcbOutput = 0;
*ppOutput = (BYTE *)NULL;
if (cbInput != 0)
```
