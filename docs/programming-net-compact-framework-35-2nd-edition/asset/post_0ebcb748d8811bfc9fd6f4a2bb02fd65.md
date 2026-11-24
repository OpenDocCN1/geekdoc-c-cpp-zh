
## TABLE 3.5: Marshal Class Members Supported by the Compact Framework (Continued)

| Marshal Member | Description |
| :--- | :--- |
| Copy to Managed Memory | |
| PtrToStringUni() | Creates a managed string from the contents of native memory |
| PtrToStructure() | Creates an object from the contents of native memory |
| ReadByte() | Reads a single byte from native memory |
| ReadInt16() | Reads two bytes from native memory |
| ReadInt32() | Reads four bytes from native memory |
| Informational | |
| IsComObject() | Hard-coded to return false |
| SizeOf() | Queries the native size of an object instance. Use to set structure size fields needed by some Win32 function calls |
| GetLastWin32Error() | Calls the GetLastError function to fetch Win32 error code |
| SystemDefaultCharSize | Read-only field for size of character in default character set (returns 2 in Compact Framework). For portability |

Some of the methods in the Marshal class let you write to native buffers, which you can then pass as parameters to native functions. Other methods from this class let you read values out of a native buffer into managed data objects. Both writing to and reading from buffers is important because the Win32 API (along with many other C-oriented APIs) makes extensive use of buffers to communicate from a caller to a called function.

## 3.6.2 Copying to Native Memory

Many parameters to native functions are simple value types passed by value. Some value types are passed by reference. For both cases, the .NET Compact Framework’s built-in P/Invoke support is sufficient. A by-reference value-type parameter causes a pointer to get sent to native code, which the .NET Compact Framework knows how to deal with. The .NET Compact Framework can even handle many structures, as long as the structure contains only simple value types. Such structures are sent as by-value parameters, which causes a pointer to get sent to native code.8 These are all the built-in cases where the .NET Compact Framework does all the work without the need to use IntPtr and Marshal.

When dealing with manual parameter passing, when the parameter direction is [in] or [in,out], you must initialize the native memory by copying values to the memory before calling the target function. In this subsection, we talk about copying to native memory.

To get some data into native memory, you first allocate a native buffer and store the resulting pointer in an IntPtr. You next call a member of the Marshal class to copy the data to the buffer. Then you pass the pointer to the native function. The final step is to free the allocated memory.

For example, we redefine the MessageBox function to accept an IntPtr for the caption instead of String, as seen in an earlier example:

```
// MessageBox with an IntPtr caption
[DllImport("coredll.dll")]
public static extern int
MessageBox(IntPtr hWnd, String lpText, IntPtr lpCaption,
UInt32 uType);
```

Notice that the IntPtr parameter is a by-value parameter. The code to call this function in response to a button click appears in Listing 3.6.

## LISTING 3.6: Calling the Native MessageBox Function

```
private void button1_Click(object sender, System.EventArgs e)
{
    // Create strings.
    string strCaption = "Caption";
    string strText = "Text";

    // Get count of characters in caption.
    int cch = strCaption.Length;

    // Create a character array from the string.
    char[] achCaption = new char[cch];
    strCaption.CopyTo(0, achCaption, 0, cch);

    // Allocate native buffer.
    IntPtr ipCaption = Marshal.AllocHGlobal((cch+1) *
    Marshal.SystemDefaultCharSize);

    if (!ipCaption.Equals(IntPtr.Zero)) {
```

8. Passing a structure by reference generates a pointer to a pointer; this is not used often, but it can be used, for example, when an unmanaged function allocates the memory and returns an array of structures.

```
// Copy the characters to the native buffer.
Marshal.Copy(achCaption, 0, ipCaption, cch);

MessageBox(IntPtr.Zero, strText, ipCaption, 0);
Marshal.FreeHGlobal(ipCaption);
}
```

The code shows the four steps you always follow when using IntPtr and Marshal to send parameter data to a native function.

- 1. Allocate the memory. The memory allocation is performed by calling the Marshal.AllocHGlobal function, a member of the Marshal class.
- 2. Copy data to that memory. We copy the data to that memory by calling the Marshal.Copy method.
- 3. Pass the pointer as a function parameter, which in our example is the third parameter to the MessageBox function. Notice that we need a different P/Invoke declaration for the MessageBox function than we encountered before: one with an IntPtr as the third parameter.
- 4. Free the memory, by calling the Marshal.FreeHGlobal function.

We might need another step if the called function wrote any values to the buffer. The additional step—after step 3 and before step 4—would be to copy those values from the buffer to managed memory.
We do not need to do this to pass a string to a native function, of course. But this same approach works on any kind of array to handle manual parameter marshaling. A string, after all, is just an array of characters. In Windows CE, of course, that means an array of 2-byte Unicode characters.

## Marshaling of the String Class

In the desktop .NET Framework, strings are marshaled automatically using a technique similar to the one shown here—memory is allocated and the string is copied to that memory. By contrast, automatic string marshaling in the .NET Compact Framework involves no extra memory and no copying, so it is faster and uses less memory. In the .NET Compact Framework, native functions get a pointer to the managed string's internal memory.

## 3.6.3 Fine-Tuning Structures with the MarshalAs Attribute

When calling a Win32 function with a pointer parameter, the caller allocates the buffer. This is a standard throughout the Win32 API. For structures that contain simple value types, the default marshalling works fine. The FindMemoryCard example shows how to handle one of the more common situations, namely when a character array is embedded within a structure.

### 3.6.3.1 Example: FindMemoryCard

Many Windows Mobile devices support removable storage, such as Compact Flash memory cards or a Secure Digital (SD) card. Even the Emulator has a form of support for removable storage, which it does by making a desktop folder appear as a storage card.

You access the storage cards using a folder name. Although one commonly used name for storage cards is (Storage Card, other variations exist on different devices and on systems with a non-English character set. To use external storage, the best practice is to query the system for the names of the external storage directories.

To determine whether a storage card slot is present, you call the following Win32 functions:

- FindFirstFlashCard
- FindNextFlashCard

These functions fill a structure named WIN32_FIND_DATA, which, incidentally, is the same structure that is filled by the general-purpose Win32 file system enumeration functions, FindFirstFile and FindNextFile:

```
typedef struct _WIN32_FIND_DATA {
DWORD dwFileAttributes;
FILETIME ftCreationTime;
FILETIME ftLastAccessTime;
FILETIME ftLastWriteTime;
DWORD nFileSizeHigh;
DWORD nFileSizeLow;
DWORD dwOID;
TCHAR cFileName[MAX_PATH];
} WIN32_FIND_DATA;
```

9. Win32 function parameters with double indirection—a pointer to a pointer—involve the called function allocating the buffer. This is rare because normally the caller—not the called function—allocates the buffer. Two examples of a called function allocating a buffer are the RAPI functions CeFindAllFiles and CeFindAllDatabases, discussed in Chapter 9.

The WIN32_FIND_DATA structure contains one element that prevents automatic parameter marshaling from working: the character array. To make the native data work in a managed-code way, it makes sense to define a structure such as the following:

```
public struct WIN32_FIND_DATA
{
    public int dwFileAttributes;
    public FILETIME ftCreationTime;
    public FILETIME ftLastAccessTime;
    public FILETIME ftLastWriteTime;
    public int nFileSizeHigh;
    public int nFileSizeLow;
    public int dwOID;
    public String cFileName;
};
```

The problem occurs for the very last element, which—from a native-code perspective—would contain a 4-byte pointer to a string object. But that's not what we want; we want to have an in-line character array. We can achieve that by adding a MarshalAs attribute into the data structure definition, as follows:

```
[MarshalAs(UnmanagedType.ByValTStr, SizeConst=MAX_PATH)]
public String cFileName;
```

This declaration assumes that the constant MAX_PATH has been defined somewhere, which we have done as follows:

```
const int MAX_PATH = 260;
```

## LISTING 3.7: The MarshalAs Attribute Making a String Appear As an In-line Array

```
public class EnumFlash
{
    public EnumFlash()
    {
    // TODO: Add constructor logic here
    }
}
```

```
const int MAX_PATH = 260;
const int WIN32_TRUE = 1;
```
