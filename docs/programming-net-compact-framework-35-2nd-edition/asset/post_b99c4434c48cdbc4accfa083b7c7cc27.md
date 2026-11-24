
defined the second parameter as an integer and then defined a set of integer flag values. But we like using enumerations, which allows IntelliSense to provide a list of possible values from within the code editing window.

## LISTING 9.6: Enumeration for File Filter and Retrieval Flags

```
public enum FAF
{
    FAF_ATTRIBUTES = 0x01,
    FAF_CREATION_TIME = 0x02,
    FAF_LASTACCESS_TIME = 0x04,
    FAF_LASTWRITE_TIME = 0x08,
    FAF_SIZE_HIGH = 0x10,
    FAF_SIZE_LOW = 0x20,
    FAF_OID = 0x40,
    FAF_NAME = 0x80,
    FAF_FLAG_COUNT = 8,
    FAF_ATTRIB_CHILDREN = 0x01000,
    FAF_ATTRIB_NO_HIDDEN = 0x02000,
    FAF_FOLDERS_ONLY = 0x040000,
    FAF_NO_HIDDEN_SYS_REMOVABLES = 0x080000,
    FAF_GETTARGET = 0x100000,
}
```

The third parameter, lpdwFoundCount, is a pointer to an integer. Passing pointers into Win32 functions is quite common, and the ref keyword provides the means in managed code to ask the compiler to generate a pointer when the function is called.

The fourth parameter, ppFindDataArray, is the trickiest: a pointer to a pointer. C# can allocate pointers but only at a cost: You must declare a function unsafe and use the /unsafe compiler switch to mark the entire program as unsafe. In some settings, your program would not be allowed to run because of the local security policy. Rather than creating an explicit pointer, we turn to the Marshal class for help.

## TABLE 9.2: Comparison between Win32 and .NET Parameter Types

| Win32 Parameter | .NET Parameter |
|---|---|
| LPCTSTR szPath | string szPath |
| DWORD dwFlags | FAF dwFlags |
| LPDWORD lpdwFoundCount | ref int lpdwFoundCount |
| LPPLCD_FIND_DATA ppFindDataArray | ref IntPtr ppFindDataArray |

Actually, all of the managed-to-unmanaged code relies on the Marshal class. All of the various declarations and attributes we create for Win32 functions are consumed by this class. With this fourth parameter, however, we need to directly call some of the static functions exported by the Marshal class.

We define the fourth parameter as IntPtr, which is not so much a type as a placeholder for a variety of different things. When calling Win32 functions, this type is used for handles (e.g., window handles, file handles) and for pointers. Because of the two levels of indirection—we are passing a pointer to a pointer—we use the ref keyword for this pointer declaration. With one level of indirection, we would use IntPtr without ref.

The ref keyword is needed both in the function declaration and in the actual function call:

```
// Start our search.
string strSearch = strDir + "*.*";

IntPtr pfdAllFiles = IntPtr.Zero; // Return pointer.
int cFound = 0; // Return count of files.

// This call looks for all files in current directory.
Rapi.CeFindAllFiles(strSearch,
Rapi.FAF_FAF_ATTRIBUTES |
Rapi.FAF_FAF_NAME,
ref cFound,
ref pfdAllFiles);
```

After this call to the CeFindAllFiles function, the fourth parameter, pfdAllFiles, holds a pointer to an array of CE_FIND_DATA values. The third parameter, cFound, holds the count of array members. The .NET definition for the CE_FIND_DATA structure appears in Listing 9.7.

## LISTING 9.7: Return Values Occupying an Array of CE_FIND_DATA Structures

```
[StructLayout(LayoutKind.Sequential, Pack=4,
CharSet=CharSet.Unicode)]
public struct CE_FIND_DATA
{
public int dwFileAttributes;
public FILETIME ftCreationTime;
public FILETIME ftLastAccessTime;
public FILETIME ftLastWriteTime;
public int nFileSizeHigh;
public int nFileSizeLow;
public int dwOID;
[ MarshalAs( UnmanagedType.ByValTStr, SizeConst=MAX_PATH) ]
public string cFileName;
};
public const int MAX_PATH = 268;
```

We have a pointer to the data, but because of the strict type checking of C#—and indeed of all .NET languages—we cannot directly access the data referenced by an IntPtr. Instead, we need help from the Marshal class.

The Marshal class resides in the System.Runtime.InteropServices namespace and is supported in both the desktop .NET Framework and the .NET Compact Framework. This class provides static functions for moving data between managed memory and unmanaged memory. We call the Marshal.PtrToStructure function, defined in the following code, to create a managed object of type CE_FIND_DATA from a block of unmanaged memory:

```
public static object PtrToStructure(
    IntPtr ptr, Type structureType );
```

The PtrToStructure function accepts an IntPtr pointer and the type of the object to create, then allocates and initializes the requested object. This function provides the “secret sauce” needed to create a .NET object from unmanaged memory. Here is how we call the PtrToStructure function in the FindProgramsFaster sample program:

```
IntPtr pfd = pfdAllFiles;
// ...
Rapi.CE_FIND_DATA fd = // Output .NET object
(Rapi.CE_FIND_DATA) // Always cast this
Marshal.PtrToStructure( // The function
    pfd, // Input Win32 ptr
    typeof(Rapi.CE_FIND_DATA)); // Output type
```

As written, this function reads a single member of the array to provide data on a single file. We read all of the elements in the array by putting the following call into a loop and increment the pointer to access each element of the array as shown here:

```
// Get ready for next loop.
pfd = (IntPtr)((int)pfd + Marshal.SizeOf(fd));
```

## The Marshal.SizeOf Method

This code shows the Marshal.SizeOf method, which is similar to the C/C++ sizeof operator.

After looping through all of the array elements, we must free the memory allocated by the CeFindAllFiles function. We do not call a Marshal class method; instead, we call a RAPI function provided especially for freeing memory allocated by CeFindAllFiles (and CeFindAllDatabases), the CeRapiFreeBuffer function, as shown here:

```
// Free memory returned by CeFindAllFiles.
Rapi.CeRapiFreeBuffer(pfdAllFiles);
```

## LISTING 9.8: The AddProgramsInDirectory Function from FindProgramsFaster

```
/// <summary>
/// AddProgramsInDirectory - Recursive function to search
/// into directory tree
/// </summary>
/// <param name="strDir">Starting directory</param>
/// <returns></returns>
private bool AddProgramsInDirectory(string strDir)
{
    Trace.WriteLine("FindPrograms: " +
        "AddProgramsInDirectory ( " + strDir + " )");

    // Update status bar through delegate function.
    strBuffer = "Searching in " + strDir + " ...";
    itReason = INVOKE_FINDFILES_STATUS_MESSAGE;
    m_tCallInvokeTarget.Invoke(m_delegateCallback,

    // As we add programs, store directory names.
    ArrayList alDirectories = new ArrayList();

    // Start our search.
    string strSearch = strDir + "*.*";

    IntPtr pfdAllFiles = IntPtr.Zero; // Return pointer.
    int cFound = 0; // Return count of files.

    // This call looks for all files in current directory.
    Rapi.CeFindAllFiles(strSearch,
        Rapi.FAF_FAF_ATTRIBUTES |
        Rapi.FAF_FAF_NAME,
        ref cFound,
        ref pfdAllFiles);

// Loop through all files found.
IntPtr pfd = pfdAllFiles;
while (cFound > 0)
{
    //
    // Here is the secret sauce. This function uses a
    // Win32 pointer to create a .NET object.
    //
    Rapi.CE_FIND_DATA fd = // Output .NET object
        (Rapi.CE_FIND_DATA) // Always cast this
        Marshal.PtrToStructure( // The function
            pfd,
            typeof(Rapi.CE_FIND_DATA)); // Output type

    string strFileName = fd.cFileName;
    int iFlag = (int)
        Rapi.FILE_ATTRIBUTE.FILE_ATTRIBUTE_DIRECTORY;
    if ((fd.dwFileAttributes & iFlag) == iFlag)
    {
        alDirectories.Add(strDir+fd.cFileName);
    }
    else
    {
        if (strFileName.EndsWith(".EXE") ||
            strFileName.EndsWith(".exe"))
        {
            m_cFiles++;

            strBuffer = strDir + fd.cFileName;
            itReason = INVOKE_FINDFILES_FINDFILE_NEWFILE;
            m_tCallInvokeTarget.Invoke(m_delegateCallback,
        }
    }

    // Get ready for next loop.
    pfd = (IntPtr)((int)pfd + Marshal.SizeOf(fd));
    cFound--;
}

// Free memory returned by CeFindAllFiles.
Rapi.CeRapiFreeBuffer(pfdAllFiles);

if (bThreadContinue && m_bIncludeSubDirs)
{

```
