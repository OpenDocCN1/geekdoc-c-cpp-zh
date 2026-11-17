+   • C++ InterOp (It Just Works [IJW])

# Platform Invoke (PInvoke).

Platform Invoke enables managed code to call unmanaged code; in other words, Platform Invoke enables .NET code to work with unmanaged code, such as COM, C++ components, ActiveX components, and Microsoft Windows API. This works by locating the exported function(s) and marshalling the function(s)’ arguments. These components and Windows API function typically reside in Dynamic Link Libraries (DLL) files on computers.

Dynamic Linked Libraries, also known as shared libraries, exist, as mentioned previously, in files that are separate from the program’s executable. This allows the program to make only one copy of the dynamic library’s files at compile time. For more information on Dynamic Linked libraries, please refer to the References section at the end of this chapter.

Just as there are dynamically linked libraries, there are statically linked libraries which function in an opposite way to the dynamic libraries. Static Libraries can be used by multiple programs, but they are locked into the programs at compile time. For more information on Static Libraries, please refer to the References section at the end of this chapter.

Marshalling transforms the memory representation of an object into a data format suitable for storage or transmission. For more information on Marshalling, please refer to the References section at the end of this chapter.

An example of PInvoke in action follows:

```
using System;
using System.Runtime.InteropServices;
class PInvoke_Example
{
    // Import the Win32 MessageBox with DllImport.
    [DllImport("user32.dll", CharSet = CharSet.Unicode)]
    public static extern int MessageBox(IntPtr hWnd, String text, String caption, uint type);
    static void Main()
    {
        // Call system MessageBox function using platform invoke.
```