| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
| :--- | :--- | :--- | :--- | :--- |
| Clipboard | Used for user-shared data synchronization | OpenClipboard | CloseClipboard | Yes |
| Critical section | Synchronization object for use in a single process | InitializeCriticalSection | DeleteCriticalSection | Yes |
| Cursor | Mouse pointer | CreateCursor LoadCursor | DestroyCursor DestroyCursor | Yes Yes |
| Database | Windows CE-property database | CeCreateDatabaseEx<br>CeOidCreateDatabaseEx<br>CeOpenDatabaseEx<br>CeOpenDatabaseEx (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version)<br>CloseHandle<br>CeCloseHandle (RAPI version) | Yes<br>Yes<br>Yes<br>Yes |
| Database enumerator | Enumerates Windows CE property databases | CeFindFirstDatabase<br>CeFindFirstDatabase (RAPI version)<br>CeFindAllDatabases (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version)<br>CloseHandle<br>CeCloseHandle (RAPI version) | Yes<br>Yes<br>Yes<br>Yes |
| Device context | Connects graphics devices, including the display screen, printers, bitmaps, and metafiles | CreateDC<br>CreateCompatibleDC<br>GetDC<br>BeginPaint | DeleteDC<br>DeleteDC<br>ReleaseDC<br>EndPaint | Yes<br>Yes<br>Yes<br>Yes |