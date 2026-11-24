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

# LISTING 9.7: Return Values Occupying an Array of CE_FIND_DATA Structures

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
```