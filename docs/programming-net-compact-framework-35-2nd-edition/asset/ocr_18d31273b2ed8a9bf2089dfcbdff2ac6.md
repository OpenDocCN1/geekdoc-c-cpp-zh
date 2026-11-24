```
((int)err).ToString("x") + ")");
else
{
    // Check for CE error.
    err = Rapi.CeGetLastError();
    if (err != (int)Rapi.ERROR.ERROR_FILE_NOT_FOUND)
    {
        strBuffer = "CE Error (code = " +
            err.ToString("x") + ")";
    }
}
if (strBuffer != string.Empty)
{
    itReason = INVOKE_FINDFILES_STATUS_MESSAGE;
    m_ctlInvokeTarget.Invoke(m_delegateCallback);
}
// Trigger that thread has ended.
m_thrd = null;
} // class FindFilesThread
} // namespace FindPrograms
```

For most purposes, the CeFindFirstFile and CeFindNextFile functions do a reasonable job of checking whether a given file exists on a device. For searching an entire file system—or even all the files in a directory—a faster approach is needed. That is why RAPI adds a faster search function not otherwise found in the regular Win32 file functions: CeFindAllFiles.

# 9.2.1.2 FindProgramsFaster: Speeding Up a File Search

How much faster is the CeFindAllFiles function? As we mentioned, a 300-second search done over a USB connection took only 15 seconds, and a 6-second search over a network link got cut to a mere 2 seconds. Obviously, using the CeFindAllFiles function is faster than using the CeFindFirstFile and CeFindNextFile functions.

Calling the CeFindAllFiles function stretches the limits of P/Invoke support and requires us to take some steps not required for simpler functions. The Win32 definition for this function appears here:

```
// Win32 function definition
BOOL CeFindAllFiles(LPCWSTR szPath, DWORD dwFlags,
    LPDWORD lpdwFoundCount, LPPLCE_FIND_DATA ppFindDataArray);
```