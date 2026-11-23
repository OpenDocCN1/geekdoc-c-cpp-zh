# TABLE 9.1: Available RAPI Functions (Continued)

| RAPI Function | Description |
|---|---|
| CeCreateDirectory | Creates a directory in the file system of a device |
| CeCreateFile | Opens a file on the device, optionally creating it at the same time |
| CeDeleteFile | Deletes a file on the device file system |
| CeFindAllFiles | Searches for all files in a given directory that match a specific criterion, returning a subset of the data returned by the normal file enumeration functions. This reduction in data causes this function to run faster than the generic file enumeration functions |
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