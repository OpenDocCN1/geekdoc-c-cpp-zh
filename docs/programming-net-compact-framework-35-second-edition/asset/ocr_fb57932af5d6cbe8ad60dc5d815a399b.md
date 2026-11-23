# TABLE B.1: Windows API Objects and Object Support Functions (Continued)

| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
| :--- | :--- | :--- | :--- | :--- |
| Process | Operating system process--maximum of 32 in Windows CE. Closing a process handle does not terminate the process | CreateProcess CeCreateProcess (RAPI version) | CloseHandle CeCloseHandle (RAPI version) | Yes |
| RAPI connection | Links a desktop program to a Windows CE smart device | CeRapiInit CeRapiInitEx | CeRapiUninit CeRapiUninit | Yes |
| Region | Defines the clipping areas for graphical output | CreateRectRgn CreateRectRgnIndirect | DeleteObject DeleteObject | Yes Yes |
| Registry key | Needed to access the registry (see Chapter 11) | RegOpenKeyEx RegCreateKeyEx | RegCloseKey | Yes |
| Resource | A read-only data object mapped to a program's address space; these functions access native resources, not managed resources | FindResource LoadResource | N/A N/A | No No |