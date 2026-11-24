# The Marshal.SizeOf Method

This code shows the Marshal.SizeOf method, which is similar to the C/C++ sizeof operator.

After looping through all of the array elements, we must free the memory allocated by the CeFindAllFiles function. We do not call a Marshal class method; instead, we call a RAPI function provided especially for freeing memory allocated by CeFindAllFiles (and CeFindAllDatabases), the CeRapiFreeBuffer function, as shown here:

```
// Free memory returned by CeFindAllFiles.
Rapi.CeRapiFreeBuffer(pfdAllFiles);
```

Listing 9.8 shows these calls in the context of the FindProgramsFaster sample program.

# LISTING 9.8: The AddProgramsInDirectory Function from FindProgramsFaster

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
    m_tCallInvokeTarget.Invoke(m_deleCallback,

    // As we add programs, store directory names.
    ArrayList alDirectories = new ArrayList();

    // Start our search.
    string strSearch = strDir + "*.*";

    IntPtr pfdAllFiles = IntPtr.Zero; // Return pointer.
    int cFound = 0; // Return count of files.

    // This call looks for all files in current directory.
```