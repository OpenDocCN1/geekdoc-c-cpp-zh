```
// Wait until child process exists
WaitForSingleObject(pi.hProcess, 0); // wait for 0 milliseconds
not INFINITE

// CLOSE THE NEWLY OPENED PROCESS AND THREAD HANDLES
if(!CloseHandle(pi.hProcess)) // close handle of the newly
created process
{
    sMsg = "";
    sMsgTemp.Format("n CDiagramEngDoc::OnHelpUsingDiagramEng() \\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("n CloseHandle(pi.hProcess) failed: %d \\n",
    GetLastError());
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, MB_OK, 0);
}

if(!CloseHandle(pi.hThread)) // close handle of the
primary thread of the newly created process
{
    sMsg = "";
    sMsgTemp.Format("n CDiagramEngDoc::OnHelpUsingDiagramEng() \\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("n CloseHandle(pi.hThread) failed: %d \\n",
    GetLastError());
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, MB_OK, 0);
}

// DiagramEng (end)
}
```

The command line argument, "cmdLine", is a character array that holds the complete statement to invoke an executable file (here, "Acrobat.exe"), whose location is specified in the Path environment variable, where the parameter to the executable (here, "UsingDiagramEng.pdf") is appended to the directory path denoting its location. The help file, "UsingDiagramEng.pdf", is to reside in the same location as the "DiagramEng.exe" executable file; hence, the GetModuleFileName() function may be called to determine the "full path and filename for the executable file containing the specified module" [2]. The arguments to the latter are (1) the handle to the module whose executable filename is being sought, which is returned by AfxGetInstanceHandle(), (2) a string pointer to contain the path of the executable ("DiagramEng.exe"), including its name, and (3) the length of the character array buffer to hold the path, here, "dirPathExe". However, since "DiagramEng.exe" is part of the path contained by "dirPathExe", the characters "DiagramEng.exe" need to be removed when specifying the directory path for the PDF document: this is done using strcpy();

Therefore, to complete the command line, the individual strings are concatenated. However, if the directory path does not contain white space, then there is no need to place quotes around it, but if it does, then the quotes are necessary. The string construction is performed as follows: (1) the initial characters are "Acrobat.exe" (note the white space following "exe"), (2) "Acrobat.exe" is then adjoined to an open quote, ", required for the directory path containing white spaces, (3) "Acrobat.exe", is then adjoined to the directory path, e.g., C:\Name+C++\Work\Diagram Eng Project\DiagramEng, and (4) finally to the PDF file is appended to the directory path, to result, e.g., in the string: Acrobat.exe "C:\Name\C++\Work\Diagram Eng Project\DiagramEng\UsingDiagramEng.pdf"