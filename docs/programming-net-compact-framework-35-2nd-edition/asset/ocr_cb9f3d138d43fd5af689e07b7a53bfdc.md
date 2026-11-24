| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
| :--- | :--- | :--- | :--- | :--- |
| Process | Operating system process--maximum process of 32 in Windows CE. Closing a process handle does not terminate the process | CreateProcess<br>CeCreateProcess (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version) | Yes |
| RAPI connection | Links a desktop program to a Windows CE smart device | CeRapiInit<br>CeRapiInitEx | CeRapiUninit<br>CeRapiUninit | Yes<br>Yes |
| Region | Defines the clipping areas for graphical output | CreateRectRgn<br>CreateRectRgnIndirect | DeleteObject<br>DeleteObject | Yes<br>Yes |
| Registry key | Needed to access the registry (see Chapter 11) | RegOpenKeyEx<br>RegCreateKeyEx | RegCloseKey | Yes |
| Resource | A read-only data object mapped to a program's address space; these functions access native resources, not managed resources | FindResource<br>LoadResource | N/A<br>N/A | No<br>No |