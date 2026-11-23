# TABLE 9.1: Available RAPI Functions (Continued)

| RAPI Function | Description |
|---|---|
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
| CeCloseHandle | Closes a database opened with CeOpenDataBaseEx (or a file opened with CeCreateFile) |