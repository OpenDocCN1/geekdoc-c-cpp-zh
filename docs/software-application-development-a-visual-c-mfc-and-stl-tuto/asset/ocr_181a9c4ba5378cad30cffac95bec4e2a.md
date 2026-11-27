# 32.3.1 CreateProcess() FUNCTION

The function prototype for the process creation function is presented here with a brief explanation of the arguments that follows closely the material presented in Ref. [2] (the interested reader should consult Ref. [2] for further details).

```
BOOL CreateProcess(
    LPCTSTR lpApplicationName,        // pointer to name of
    executable module
    LPTSTR lpCommandLine,             // pointer to command
    line string
    LPSECURITY_ATTRIBUTES lpProcessAttributes, // process security
    attributes
    LPSECURITY_ATTRIBUTES lpThreadAttributes,  // thread security
    attributes
    BOOL bInheritedHandles,           // handle inheritance
    flag
    DWORD dwCreationFlags,            // creation flags
    LPVOID lpEnvironment,             // pointer to new
    environment block
    LPCSTR lpCurrentDirectory,        // pointer to current
    directory name
    LPSTARTUPINFO lpStartupInfo,      // pointer to STARTUPINFO
    LPPROCESS_INFORMATION lpProcessInformation // pointer to
    PROCESS_INFORMATION
);
```

The application name pointer, "lpApplicationName", is set to NULL, since the command line argument, "lpCommandLine", is a concatenation of the executable name "Acrobat.exe" (the directory path denoting the location of the "UsingDiagramEng.pdf" and the PDF file (parameter) itself. The pointer-to-LPSECURITY_ATTRIBUTES-type arguments, "lpProcessAttributes" and "lpThreadAttributes", are both NULL, indicating that the returned handle cannot be inherited by child processes. The handle inheritance flag, "bInheritedHandles", is set to FALSE, implying that the new process does not inherit handles from the calling process. The DWORD, "dwCreatingFlags", argument specifies flags that control the priority class and the creation of the process; here, this is set to zero, indicating no creation flags are used. The "lpEnvironment" argument is a pointer to an environment block for the new process; here, it is NULL, specifying that the new process uses the environment of the calling process. The "lpCurrentDirectory" argument is a pointer to a string specifying the drive and directory for the child process. NULL implies that the new process is created with the same drive and directory as the calling process. The STARTUPINFO structure "lpStartupInfo", is used to specify the appearance of the main window for the new process: in the following code, the address of the structure-type variable is passed as an argument. The PROCESS_INFORMATION structure, "lpProcessInformation", is used to receive identification information about the new process: the address of this structure-type variable is passed as an argument as shown in the following.

# 32.3.2 OnHelpUsingDiagramEng() FUNCTION

The structure of the OnHelpUsingDiagramEng() function in the following, and the manner in which the CreateProcess() function is called, follows an article titled "Creating Processes" found on the Microsoft Developer Network website [3]. The main tasks of the function are as follows: (1) set up the arguments for the CreateProcess() function, (2) call CreateProcess(), (3) wait for the process if appropriate using WaitForSingleObject(), and (4) close the handles of the newly created process by calling CloseHandle().