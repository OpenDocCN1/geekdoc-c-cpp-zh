
We wrote two sample programs—FindPrograms and FindPrograms-Faster—to show how to access a device file system. Both programs search for executable files, adding to a ListBox control the full pathname for programs found. Both sample programs report the search time in the status bar. Figure 9.1 shows FindPrograms after searching for all programs in all directories. You can run a program on a device by selecting the program from the list and clicking on the Run button.

Our two sample programs are identical except in how they access the device file system. FindPrograms uses a standard Win32 approach: the CeFindFirstFile and CeFindNextFile functions. With this approach, it took five minutes to build a complete list of program files from a Pocket PC 2002 (on a Pocket PC connected via USB). As its name suggests, FindPrograms-Faster performs a faster search by using another approach to search the file system: the CeFindAllFiles function. This function is faster because it lets you pick a subset of the per-file data that you want to query. By reducing the amount of data that has to be moved from the device to the desktop, you get the results faster.

So, how much faster is the CeFindAllFiles function? When connected via USB, the search time was reduced to 15 seconds from 300+ seconds in the original program. We then did the same tests using a 10Mbps network connection, and the search time dropped further still. Our first program did a full search in six seconds. The second program again dropped the time, finishing its search in just two seconds.

![](img/2f1aa64dd495785f02701c4a6de4cd61_511_0.png)

FIGURE 9.1: FindPrograms, Which Uses Remote Functions to Locate Executable Programs

## 9.2.1.1 FindPrograms: Using RAPI to Find Files in the Device File System

This program uses RAPI functions to search for executable files and allows a user to start a program running. This program has three source files: MainForm.cs, RapiStartupThread.cs, and RapiFindFilesThread.cs. As usual, MainForm.cs has the user interface code. The RAPI startup code can be found in RapiStartupThread.cs (which appears earlier in this chapter in Listing 9.2).

The third file, RapiFindFilesThread.cs, contains all of the code for the actual file system search. As with the RAPI startup we discussed earlier, our RAPI file search is done on a background thread. Results get sent to user interface threads using the thread-safe Control.Invoke mechanism. The source code for the FindFilesThread class contains the following member functions:

- FindFilesThread (class constructor)
- Run
- ThreadMainFindFiles
- AddProgramsInDirectory
- FetchAndDisplayError

The constructor makes a local copy of startup data and nothing more, once again leaving the real startup work to an initialization function. In this case, that means the Run function.

The Run function creates a thread that runs on the ThreadMainFindFiles thread entry point. That function, in turn, calls back to the main form with a FINDFILE_QUERYSTARTPATH request through the interthread invoke delegate, deleCallback (as shown in the following code excerpt) and then calls the AddProgramsInDirectory function:

```
itReason = INVOKE_FINDFILES.FINDFILE_QUERYSTARTPATH;
m_ctlInvokeTarget.Invoke(m_deleCallback);
string strPath = strBuffer;
AddProgramsInDirectory(strPath);
```

The AddProgramsInDirectory function does the actual work of calling RAPI file search functions. This function is recursive, to handle situations when the user clicks the Sub-directories checkbox. When checked, the function drills down into other subdirectories in search of more program files. As directories are encountered, they are added to a list—actually an ArrayList—and when the search in the current directory is complete, a subdirectory search is started.

The last function, FetchAndDisplayError, sends error information to the user interface thread in case of failure.

Listing 9.5 contains the code for the RapiFindFilesThread.cs source file, which provides the support for the background thread that actually does the search for a file.

### LISTING 9.5: RapiFindFilesThread.cs Managing the Background Thread That Searches for a File

```
// Program Name: FindPrograms.exe
// File Name: RapiFindFilesThread.cs - Creates a background
// thread to retrieve file names from the device
//
// Code from __.NET Compact Framework Programming with C#__
// and __.NET Compact Framework Programming with Visual Basic .NET__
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
    /// FindFilesThread wraps a thread that supports
    /// RAPI search of device directory.
    /// </summary>
    public class FilesThread
    {
        public string strBuffer; // Interthread buffer
        public INVOKE_FINDFILES itReason; // Interthread reason

        private Thread m_thrd = null; // The contained thread
        private Control m_ctlInvokeTarget; // Interthread control
        private EventHandler m_deleCallback; // Interthread delegate
        private bool m_bContinue; // Continue flag
        private bool m_bIncludeSubDirs = false; // Search subdirs
        private int m_cFiles = 0; // File find counter

        public bool bThreadContinue // Continue property
        {
            get { return m_bContinue; }
            set { m_bContinue = value; }
        }

        /// <summary>
        /// FindFilesThread - Constructor
        /// </summary>
        /// <param name="ctl">Owner control</param>
        /// <param name="dele">Delegate to invoke</param>
        public FindFilesThread(Control ctl, EventHandler dele)
        {
            bThreadContinue = true;
            m_ctlInvokeTarget = ctl; // Who to call
            m_deleCallback = dele; // How to call
        }

        /// <summary>
        /// Run - Init function for file find thread
        /// </summary>
        /// <param name="bSubDirs"></param>
        /// <returns></returns>
        public bool Run(bool bSubDirs)
        {
            ThreadStart ts = null;
            ts = new ThreadStart(ThreadMainFindFiles);
            if (ts == null)
                return false;

            m_bIncludeSubDirs = bSubDirs;

            m_thrd = new Thread(ts);
            m_thrd.Start();
            return true;
        }

        /// <summary>
        /// ThreadMainFindFiles - Main thread for file find thread
        /// </summary>
        private void ThreadMainFindFiles()
        {
            int cTicks = Environment.TickCount;

            itReason = INVOKE_FINDFILES.FINDFILE_QUERYSTARTPATH;
            m_ctlInvokeTarget.Invoke(m_deleCallback);
            string strPath = strBuffer;
            AddProgramsInDirectory(strPath);

            int cSeconds =
            (Environment.TickCount - cTicks + 500) / 1000;
            if (bThreadContinue)
            {
            // Send message for search time.
            strBuffer = "Ready - " + m_cFiles +
            " programs found in " + cSeconds + " seconds.";
            itReason = INVOKE_FINDFILES.STATUS_MESSAGE;
            m_ctlInvokeTarget.Invoke(m_deleCallback);
            // Trigger that search is done.
            itReason = INVOKE_FINDFILES.FINDFILE_COMPLETE;
            m_ctlInvokeTarget.Invoke(m_deleCallback);
            }
        }

        /// <summary>
        /// AddProgramsInDirectory - Recursive function to search
        /// into directory tree.
        /// </summary>
        /// <param name="strDir">Starting directory</param>
        /// <returns></returns>
        private bool AddProgramsInDirectory(string strDir)
        {
        Trace.WriteLine("FindPrograms: " +
        "AddProgramsInDirectory (" + strDir + ")");

        // Update status bar through delegate function.
        strBuffer = "Searching in " + strDir + "...";
        itReason = INVOKE_FINDFILES.STATUS_MESSAGE;
        m_ctlInvokeTarget.Invoke(m_deleCallback);
        // As we add programs, store directory names.
        ArrayList alDirectories = new ArrayList();
        Rapi.CE_FIND_DATA fd = new Rapi.CE_FIND_DATA();
        // Start our search.
        string strSearch = strDir + "\\*.*";
        IntPtr hff = Rapi.CeFindFirstFile(strSearch, ref fd);
        if ((int)hff == -1)
        {
        FetchAndDisplayError();
        }
        else
        {
