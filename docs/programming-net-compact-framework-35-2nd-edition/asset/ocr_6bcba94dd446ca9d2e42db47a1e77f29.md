# ## 9.2.1.1 FindPrograms: Using RAPI to Find Files in the Device File System

This program uses RAPI functions to search for executable files and allows a user to start a program running. This program has three source files: MainForm.cs, RapiStartupThread.cs, and RapiFindFilesThread.cs. As usual, MainForm.cs has the user interface code. The RAPI startup code can be found in RapiStartupThread.cs (which appears earlier in this chapter in Listing 9.2).

The third file, RapiFindFilesThread.cs, contains all of the code for the actual file system search. As with the RAPI startup we discussed earlier, our RAPI file search is done on a background thread. Results get sent to user interface threads using the thread-safe Control.Invoke mechanism. The source code for the FindFilesThread class contains the following member functions:

+   - FindFilesThread (class constructor)
+   - Run
+   - ThreadMainFindFiles
+   - AddProgramsInDirectory
+   - FetchAndDisplayError

The constructor makes a local copy of startup data and nothing more, once again leaving the real startup work to an initialization function. In this case, that means the Run function.

The Run function creates a thread that runs on the ThreadMainFindFiles thread entry point. That function, in turn, calls back to the main form with a FINDFILE_QUERYSTARTPATH request through the interthread invoke delegate, delecallback (as shown in the following code excerpt) and then calls the AddProgramsInDirectory function:

```
itReason = INVOKE_FINDFILES_FINDFILE_QUERYSTARTPATH;
ctlInvokeTarget.Invoke(deleCallback);
string strPath = strBuffer;
AddProgramsInDirectory(strPath);
```

The AddProgramsInDirectory function does the actual work of calling RAPI file search functions. This function is recursive, to handle situations when the user clicks the Sub-directories checkbox. When checked, the function drills down into other subdirectories in search of more program files. As directories are encountered, they are added to a list—actually an