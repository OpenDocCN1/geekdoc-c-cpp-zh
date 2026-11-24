ArrayList—and when the search in the current directory is complete, a subdirectory search is started.

The last function, FetchAndDisplayError, sends error information to the user interface thread in case of failure.

Listing 9.5 contains the code for the RapifindFilesThread.cs source file, which provides the support for the background thread that actually does the search for a file.

# LISTING 9.5: RapifindFilesThread.cs Managing the Background Thread That Searches for a File

```
// Program Name: FindPrograms.exe
// File Name: RapifindFilesThread.cs - Creates a background
// thread to retrieve file names from the device
//
// Code from _.NET Compact Framework Programming with C#_
// and _.NET Compact Framework Programming with Visual Basic .NET_
// Authored by Paul Yao and David Durant.
//
using System;
using System.Threading;
using System.Collections;
using System.Windows.Forms;
using System.Diagnostics;
using YaoDurant.Win32;

namespace FindPrograms
{
    // Reasons our thread invokes user interface thread
    public enum INVOKE_FINDFILES
    {
        FINDFILE_QUERYSTARTPATH,
        FINDFILE_NEWFILE,
        FINDFILE_COMPLETE,
        STATUS_MESSAGE
    }

    /// <summary>
    // FindFiles thread wraps a thread that supports
    // RAPI search of device directory.
    /// </summary>
    public class FindFilesThread
    {
        public string strBuffer; // Interthread buffer
        public INVOKE_FINDFILES itReason; // Interthread reason
        private Thread m_thrd = null; // The contained thread
```