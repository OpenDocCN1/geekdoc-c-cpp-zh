# TABLE B.1: Windows API Objects and Object Support Functions (Continued)

| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
| :--- | :--- | :--- | :--- | :--- |
| Semaphore | A type of Win32 synchronization object | CreateSemaphore | CloseHandle | Yes |
| Socket | Part of a network API | socket | closesocket | Yes |
| String resource | Native string tables support localization and delayed loading of string data | LoadString | N/A | No |
| Thread | The unit of scheduling in the operating system; after starting a thread, must close handle to allow object cleanup | CreateThread | CloseHandle | Yes |
| Timer | Low-resolution timer oriented to the user interface | SetTimer | KillTimer | No |
| Window | Visible user interface object, dialog box, dialog box control, and so on | CreateWindow CreateWindowEx | DestroyWindow DestroyWindow | Yes Yes |