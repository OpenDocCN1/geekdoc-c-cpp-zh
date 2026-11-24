
in the object store, so you can create a database, delete a database, add or remove database records, and read or write individual property values.

RAPI function names have a Ce prefix to distinguish them from non-RAPI functions. For example, the Win32 file open function is CreateFile; its RAPI equivalent is CeCreateFile. Once opened, the RAPI function to read a file is CeReadFile and the RAPI close file function is CeCloseHandle.

Some RAPI functions have hierarchical names as their device-side-counterpart. This is true for CE-specific functions, which already have a Ce prefix. This means that, for example, CeReadRecordProps is the name of both a desktop-side RAPI function and a device-side function.

## 9.1.1 Available RAPI Functions

RAPI functions reside on Windows XP and on Windows Vista in the file rapi.dll, which gets installed to a desktop system when ActiveSync is installed. On Windows Vista, this library gets installed when the Windows Mobile Device Manager has been installed.

We divide the 78 RAPI functions into the following eight groups:

- 1. RAPI Support
- 2. Run Program/Load DLL
- 3. File System
- 4. Registry
- 5. CE Property Database
- 6. Object Store Queries
- 7. System Information
- 8. Remote Windowing

Table 9.1 provides details of each group. Although most RAPI functions have an equivalent Win32 function in Windows CE, a few RAPI functions have no Win32 equivalent, such as those used for RAPI management and support. In two cases—CeFindAllFiles and CeFindAllDatabases—functions were created specifically to boost performance. These two functions access a user-defined subset in a query, allowing for faster queries of available files or databases.

## 9.1.2 Building .NET ActiveSync Applications

Because ActiveSync applications run on the desktop, when you build them in Visual Studio .NET you do not create a smart-device application. Instead, you pick any of the various desktop project types. You can build ActiveSync applications either as managed (.NET) applications or as unmanaged (Win32) applications. This book does not cover the Win32 approach because it is covered elsewhere.1 This chapter focuses instead on building managed-code ActiveSync applications.

### TABLE 9.1: Available RAPI Functions

| RAPI Function | Description |
| :--- | :--- |
| Group 1: RAPI Support | |
| CeRapiInit | Is a blocking initialization function |
| CeRapiInitEx | Is a nonblocking initialization function that returns a Win32 event handle that gets signaled when a connection is complete |
| CeRapiUninit | Cleans up for CeRapiInit and CeRapiInitEx |
| CeRapiGetError | Queries for RAPI-specific errors |
| CeGetLastError | Queries for non-RAPI device-side errors (equivalent to GetLastError) |
| CeRapiFreeBuffer | Is a free buffer allocated by various functions, including CeFindAllFiles and CeFindAllDatabases |
| Group 2: Run Program/Load DLL | |
| CeCreateProcess | Starts a program running on the Windows CE device |
| CeRapiInvoke | Calls a named function in a named Win32 dynamic link library (DLL) on a Windows CE device. Does not support generic RPCs to DLLs because the function called must take a specific set of parameters |
| Group 3: File System | |
| CeCloseHandle | Closes a file opened with a call to CeCreateFile (or a database opened with CeOpenDatabaseEx) |
| CeCopyFile | Copies a file on the device to another location on the device (does not copy between the device and the desktop system) |
| CeCreateDirectory | Creates a directory in the file system of a device |
| CeCreateFile | Opens a file on the device, optionally creating it at the same time |
| CeDeleteFile | Deletes a file on the device file system |
| CeFindAllFiles | Searches for all files in a given directory that match a specific criterion, returning a subset of the data returned by the normal file enumeration functions. This reduction in data causes this function to run faster than the generic file enumeration functions. |
| CeFindClose | Cleans up file enumeration begun with a call to CeFindFirstFile |
| CeFindFirstFile | Starts file enumeration in a given directory for specific search criteria |
| CeFindNextFile | Continues file enumeration begun with a call to CeFindFirstFile |
| CeGetFileAttributes | Queries the attribute of a file in the device file system |
| CeGetFileSize | Queries file size |
| CeGetFileTime | Queries creation, last accessed, and last modified date and time |
| CeGetSpecialFolderPath | Gets the pathname for shell file system folders |
| CeGetTempPath | Gets the path to the temporary directory |
| CeMoveFile | Renames an existing file or directory on a device. Files can be moved between different drives; directories can be moved only to a different location on the existing drive |
| CeReadFile | Reads a number of bytes from a file opened with a call to CeCreateFile |
| CeRemoveDirectory | Deletes an existing empty directory |
| CeSetEndOfFile | Truncates the file at the current position of the file pointer |
| CeSetFileAttributes | Modifies the file attribute flags to enable or disable the following bits: archive, hidden, normal, read-only, system, and temporary |
| CeSetFilePointer | Moves the file pointer in a file opened with CeCreateFile |
| CeSetFileTime | Modifies the directory entry for a file on a device to change the associated created, last accessed, or modified time |
| CeSHCreateShortcut | Creates a program shortcut on the remote device |
| CeSHGetShortcutTarget | Queries the path stored in an existing shortcut |
| CeWriteFile | Writes a number of bytes to a file opened with a call to CeCreateFile |
| Group 4: Registry | |
| CeRegCloseKey | Closes a registry key opened with a call to either CeRegOpenKeyEx or CeRegCreateKeyEx |
| CeRegCreateKeyEx | Creates a new registry key or opens an existing registry key |
| CeRegDeleteKey | Deletes a named subkey and the associated value in the registry. If the named subkey has subkeys under it, the call fails |
| CeRegDeleteValue | Deletes one value from the specified registry node |
| CeRegEnumKeyEx | Enumerates the subkeys of an indicated registry node |
| CeRegEnumValue | Enumerates the values in an indicated registry node |
| CeRegOpenKeyEx | Opens a registry node |
| CeRegQueryInfoKey | Queries details about a given registry node, including the number of subkeys and the length of the longest subkey name |
| CeRegQueryValueEx | Fetches a value from a registry node |
| CeRegSetValueEx | Writes a value to a registry node |
| Group 5: CE Property Database | |
| CeCloseHandle | Closes a database opened with CeOpenDatabaseEx (or a file opened with CeCreateFile) |
| CeCreateDatabase | Creates a new property database (obsolete—use CeCreateDatabaseEx instead) |
| CeCreateDatabaseEx | Creates a new property database with an associated GUID |
| CeDeleteDatabase | Deletes a database by object ID value |
| CeDeleteDatabaseEx | Deletes a database by object ID and GUID |
| CeDeleteRecord | Deletes a database record |
| CeEnumDBVolumes | Enumerates all mounted property database volumes |
| CeFindAllDatabases | Returns a subset of the data returned by the general-purpose database enumeration functions. The reduction in requested data causes this to run faster than the general-purpose enumeration functions |
| CeFindFirstDatabase | Starts enumerating all property databases in the object store |
| CeFindFirstDatabaseEx | Starts enumerating all property databases in the system or on the indicated database volume |
| CeFindNextDatabase | Continues enumeration started with CeFindFirstDatabase |
| CeFindNextDatabaseEx | Continues enumeration started with CeFindFirstDatabaseEx |
| CeFlushDBVol | Forces a save of database changes from program memory to storage |
| CeMountDBVol | Issues a mount request for a database volume |
| CeOpenDatabase | Opens a database (obsolete—use CeOpenDatabaseEx instead) |
| CeOpenDatabaseEx | Opens a database by name or by GUID |
| CeReadRecordProps | Reads a database record |
| CeReadRecordPropsEx | Reads a database record, optionally allocating memory from a provided Win32 heap |
| CeSeekDatabase | Sets the current database record based on selection criteria |
