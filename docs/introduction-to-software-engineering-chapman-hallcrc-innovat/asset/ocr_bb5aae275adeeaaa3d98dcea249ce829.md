the operating system ( a so-called mini-kernel) software frequently must be loaded first. After this, the first portion is used to install a second portion (the entire kernel and the root file system). The second portion is then used to install additional portions (such as the complete/var file system), and so on.

Because of the issues previously raised in this chapter concerning potential failures during delivery, successful software installation often depends on having precise knowledge of the software that has already been installed on the system. Inconsistencies must be noted, particularly with major upgrades of software. The best installation software utilities often include an installation log to aid in troubleshooting.

We note explicitly that the same ideas, if not the same specific details, apply to such utilities as the “Setup” and Windows Installer for Microsoft Windows (multiple versions), Stuff Expander, and the VISE installer for the Mac, and others. These utilities are often invoked with formatted text files.

As an example of the use of the Setup utility, a small portion of the input file for installation of the OSA analyzer developed by Aaron Rogers, Sean Armstrong, and Melvin Henry that we discussed earlier is given next. Note that the file indicates the name of the executable file, path names where library files can be found, links to dynamically linked libraries (DLLs), and a check of the Windows Registry to determine if the most recent versions of library files are present or need to be updated.

```
[Bootstrap]
SetupTitle=Install
SetupText=Copying Files, please stand by.
CabFile=Omega Source Analyzer.CAB
Spawn=Setup1.exe
Uninstall=st6unst.exe
TmpDir=msftgws.pdw
[IconGroups]
Group0=Omega Source Analyzer v1.0
PrivateGroup=True
Parent0=$(Programs)
[Omega Source Analyzer v1.0]
Icon1=""Omega Source Analyzer.exe""
Title1=Omega Source Analyzer v1.0
StartIn1=$($AppPath)
[Setup]
Title=Omega Source Analyzer v1.0
DefaultDir=$(ProgramFiles)\osaproj
AppExe=Omega Source Analyzer.exe
AppToUninstall=Omega Source Analyzer.exe
```

In the remainder of this section we will describe the dmalloc shareware solution to some issues with most standard C library memory allocation functions. This software is