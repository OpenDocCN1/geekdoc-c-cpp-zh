in the object store, so you can create a database, delete a database, add or remove database records, and read or write individual property values.

RAPI function names have a Ce prefix to distinguish them from non-RAPI functions. For example, the Win32 file open function is CreateFile; its RAPI equivalent is CeCreateFile. Once opened, the RAPI function to read a file is CeReadFile and the RAPI close file function is CeCloseHandle.

Some RAPI functions have heirarchical names as their device-side-counterpart. This is true for CE-specific functions, which already have a Ce prefix. This means that, for example, CeReadRecordProgs is the name of both a desktop-side RAPI function and a device-side function.

# 9.1.1 Available RAPI Functions

RAPI functions reside on Windows XP and on Windows Vista in the file rapi.dll, which gets installed to a desktop system when ActiveSync is installed. On Windows Vista, this library gets installed when the Windows Mobile Device Manager has been installed.

We divide the 78 RAPI functions into the following eight groups:

+   1. RAPI Support
+   2. Run Program/Load DLL
+   3. File System
+   4. Registry
+   5. CE Property Database
+   6. Object Store Queries
+   7. System Information
+   8. Remote Windowing

Table 9.1 provides details of each group. Although most RAPI functions have an equivalent Win32 function in Windows CE, a few RAPI functions have no Win32 equivalent, such as those used for RAPI management and support. In two cases—CeFindAllFiles and CeFindAllDatabases—functions were created specifically to boost performance. These two functions access a user-defined subset in a query, allowing for faster queries of available files or databases.

# 9.1.2 Building .NET ActiveSync Applications

Because ActiveSync applications run on the desktop, when you build them in Visual Studio .NET you do not create a smart-device application. Instead, you pick any of the various desktop project types. You can build