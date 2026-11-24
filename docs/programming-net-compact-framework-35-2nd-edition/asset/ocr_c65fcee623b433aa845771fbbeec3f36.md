The first element in this structure, dwLength, must be set to the size of the structure before the call to the GlobalMemoryStatus function.

After declaring this data structure, you then allocate and initialize the MEMORYSTATUS structure:

```
MEMORYSTATUS ms = new MEMORYSTATUS();
ms.dwLength = Marshal.SizeOf(ms);
```

As occurs so often for Win32 functions, we set a member of the structure—dwLength—to the size of the structure we are passing. To get the structure size, we rely on a static method in the Marshal class: SizeOf. Once the dwLength field has been initialized, we can then call the GlobalMemoryStatus function. Listing 3.3 shows the complete source code for our .NET program that allocates the needed data structure, calls the Win32 function, and reports the results in a message box. An example of the output appears in Figure 3.3.

# LISTING 3.3: Using P/Invoke in the MemoryStatus Function to Pass Structures That Contain Simple Types

```
// Program Name: MemoryStatus.exe
// File Name: MemoryStatus.cpp - Displays system memory status
// by calling a Win32 function and passing a pointer to a data
// structure.
// Code from _.NET Compact Framework Programming with C#_
// and _.NET Compact Framework Programming with Visual Basic .NET_
// Authored by Paul Yao and David Durant.
//
using System;
using System.Text;
using System.Runtime.InteropServices;
using System.Windows.Forms;

namespace MemoryStatus
{
    public class MemoryStatus
    {
        [DllImport("coredll.dll")]
        public static extern
        void GlobalMemoryStatus(ref MEMORYSTATUS lpBuffer);
```