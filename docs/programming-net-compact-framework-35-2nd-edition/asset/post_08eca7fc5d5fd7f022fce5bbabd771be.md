
## TABLE 9.1: Available RAPI Functions (Continued)

| RAPI Function | Description |
|---|---|
| CeSetDatabaseInfo | Modifies various database attributes, including name, type, and sort order |
| CeSetDatabaseInfoEx | Modifies various database attributes, including name, type, and sort order, as well as the GUID |
| CeUnmountDBVol | Unmounts a database volume mounted with an earlier call to CeMountDBVol |
| CeWriteRecordProps | Writes a record to the database |
| Group 6: Object Store Queries | |
| CeOidGetInfo | Queries the type of record located within the object store for a given object ID value |
| CeOidGetInfoEx | Queries the type of record in the object store, or for any mounted database volume, for a given object ID value |
| CeGetStoreInformation | Queries the total size and free space for the object store |
| Group 7: System Information | |
| CeCheckPassword | Compares an entered password to a mobile device password, as set in the Windows CE Control Panel. A password is not passed as a parameter in the normal RAPI startup functions because—when password protection is enabled on a device—ActiveSync automatically prompts for a valid password before allowing the RAPI connection to be established. You would likely check the password only for an extra measure of security before performing an especially sensitive operation |
| CeGetDesktopDeviceCaps | Queries the graphics capabilities of a remote device (this is equivalent to the GetDeviceCaps graphics capability query function) |
| CeGetSystemInfo | Queries the CPU and memory architecture of a remote device |
| CeGetSystemMetrics | Queries the size of elements on the user interface of the remote system, including the width and height of window borders, icons, scroll bars, etc. |
| Group 8: Remote Windowing | |
| CeGetSystemPowerStatusEx | Queries the battery status and whether wall power is available |
| CeGetVersionEx | Queries Windows CE operating system version information |
| CeGlobalMemoryStatus | Queries available memory load, amount of physical memory, and available virtual memory |
| CeGetClassName | Queries the window class name for a given window handle |
| CeGetWindow | Walks the window hierarchy of the remote device |
| CeGetWindowLong | Queries the state information for an indicated window |
| CeGetWindowText | Queries the text of an indicated window |

If you plan to call ActiveSync from managed code, you need P/Invoke wrappers to access the Win32 ActiveSync libraries. We built two sets of wrappers—one in C# and the other in Visual Basic—that are included with the source code you can download from the book’s source code Web site. We used the P/Invoke Wizard introduced in Chapter 3, Platform Invoke, and then fine-tuned the output by hand. As we mentioned earlier, you can download the P/Invoke Wizard from The Paul Yao Company Web site.2

## 9.1.3 RAPI Startup and Shutdown

Like other Win32 API function sets, RAPI has startup and shutdown functions. Before calling any other RAPI function, you must call a startup function: either CeRapiInit or CeRapiInitEx. The difference is that the first function is a blocking function and the second is not.

When startup is a success, your program does its work and then calls the shutdown function, CeRapiUninit. If you call a startup function, you must always call the shutdown function. This is true even if the startup fails. When we have run programs that did not follow this guideline, we’ve noticed that ActiveSync itself stops running properly until the offending program terminates.

### 9.1.3.1 CeRapiInit versus CeRapiInitEx

At first glance, the CeRapiInit function seems the simplest way to establish a RAPI connection. But this is a blocking function, so a call at the wrong time causes a thread to hang, keeping a program in memory when it was supposed to have ended. By contrast, CeRapiInitEx is a nonblocking function.

The CeRapiInitEx function notifies the caller that a connection has been established through a Win32 event (you can wrap a .NET event object around a Win32 event). This function accepts a pointer to a RAPIINIT structure for input, and it returns an HRESULT result code. Here are the C# declarations for the CeRapiInitEx function and the required RAPIINIT structure:

```csharp
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int CeRapiInitEx (ref RAPIINIT pRapiInit);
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

### Handling Win32 HRESULT Values

Treat Win32 HRESULT values as int values to stay compatible with the Common Language Specification. Avoid an overflow in C# with the unchecked keyword as shown here:

```csharp
int E_FAIL = unchecked((int)0x80004005);
```

To call the CeRapiInitEx function, first allocate a RAPIINIT structure and set the cbSize member to the structure size. If you set the incorrect size, the CeRapiInitEx function returns an error (like many other Win32 functions). On return from the function call, the other two structure members hold return values. A Win32 event handle is returned in the location referenced by the second parameter, hRapiInit. After that event becomes signaled, hrRapiInit holds the initialization result code.

### 9.1.3.2 Shutdown with CeRapiUninit

After any call to a RAPI initialization function—whether or not a connection was established—you must call the CeRapiUninit function. The C# P/Invoke wrapper for this function is shown here:

```csharp
[DllImport("rapi.dll")]
public static extern int CeRapiInit();
```

### 9.1.3.3 Two Approaches to Startup

So far, we have looked at two functions and one structure that provide the first two functions you will need for all RAPI code you write. Now it's time to look at these elements in the context of real working code. We are going to show two different approaches to handling RAPI startup. The first is short and self-contained, suitable for showing all the startup details in one place. The second is a more real-world approach that involves creating a worker thread to handle the startup activity.

Approach 1: Simple, Single-Threaded RAPI Startup Listing 9.1 shows the simplest possible RAPI startup and shutdown. This program includes all needed P/Invoke declarations for the two required rapi.dll functions: CeRapiInitEx and CeRapiUninit. This program provides a quick starting point for experimenting with other RAPI functions.

## LISTING 9.1: RapiStartup.cs with Simplest Possible RAPI Startup and Shutdown

```csharp
// RapiStartup.cs - Simple thread-free RAPI startup
// with all P/Invoke declarations included
//
// Code from _.NET Compact Framework Programming with C#_
// and _.NET Compact Framework Programming with Visual Basic .NET_
// Authored by Paul Yao and David Durant.
//
using System;
using System.Threading;
using System.Windows.Forms;
using System.Runtime.InteropServices;

namespace RapiStartup
{
    public class RapiStartup
    {
        const string m_strAppName = "RapiStartup";

        public RapiStartup()
        {
        }

        // ------------------------------------------------------------
        // rapi.dll Definitions
        // ------------------------------------------------------------
        public struct RAPIINIT
        {
            public int cbSize;
            public IntPtr hRapiInit;
            public int hrRapiInit;
        };

        [DllImport("rapi.dll", CharSet=CharSet.Unicode)]
        public static extern int CeRapiInitEx (ref RAPIINIT p);
        [DllImport("rapi.dll", CharSet=CharSet.Unicode)]
        public static extern int CeRapiUninit ();

        public const int S_OK = 0;

        // ------------------------------------------------------------
        // Main -- Program entry point
        // ------------------------------------------------------------
        public static void Main()
        {
            // Allocate structure for call to CeRapiInitEx.
            RAPIINIT ri = new RAPIINIT();
            ri.cbSize = Marshal.SizeOf(ri);

            // Call the init function.
            int hr = CeRapiInitEx(ref ri);

            // Wrap event handle in the corresponding .NET object.
            ManualResetEvent mrev = new ManualResetEvent(false);
            mrev.Handle = ri.hRapiInit;

            // Wait five seconds, then fail.
            if ((mrev.WaitOne(5000, false)) && ri.hrRapiInit == S_OK)
            {
                // Connection is established.
                MessageBox.Show("Connection Established",
                    m_strAppName);
            }
            else
            {
                // On failure, disconnect from RAPI.
                CeRapiUninit();

                MessageBox.Show("Timeout - No Device", m_strAppName);
                return;
            }

            // If we get here, we have established a RAPI connection.

            // ToDo: Put your RAPI calls here...

            // Clean up.
        }
    }
}
```
