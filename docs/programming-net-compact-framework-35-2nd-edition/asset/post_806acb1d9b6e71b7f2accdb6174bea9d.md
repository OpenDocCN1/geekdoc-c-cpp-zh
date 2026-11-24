
## Table B.1: Windows API Objects and Object Support Functions

| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
| :--- | :--- | :--- | :--- | :--- |
| Accelerators | Keyboard accelerators | CreateAcceleratorTable LoadAccelerators | DestroyAcceleratorTable | Yes |
| Atoms | String table | GlobalAddAtom | GlobalFreeAtom | Yes |
| Bitmap: new with no initialization | Device-dependent bitmap (DDB) | CreateBitmap CreateCompatibleBitmap | DeleteObject DeleteObject | Yes |
| Bitmap: in-memory DIB, with no initialization | Device-independent bitmap (DIB) | CreateDIBSection | DeleteObject | Yes |
| Bitmap: from resource | DDB | LoadBitmap | DeleteObject | Yes |
| Bitmap: from a file | DDB | LoadImage SHLoadDIBitmap | DeleteObject DeleteObject | Yes |
| Bitmap: from a GIF | DDB | SHLoadImageFile SHLoadImageResource | DeleteObject DeleteObject | Yes |
| Brush | Used for filling areas | CreateDIBPatternBrushPt CreatePatternBrush CreateSolidBrush | DeleteObject DeleteObject DeleteObject | Yes |
| Caret | Keyboard pointer | CreateCaret | DestroyCaret | Yes |
| Clipboard | Used for user-shared data synchronization | OpenClipboard | CloseClipboard | Yes |
| Critical section | Synchronization object for use in a single process | InitializeCriticalSection | DeleteCriticalSection | Yes |
| Cursor | Mouse pointer | CreateCursor LoadCursor | DestroyCursor DestroyCursor | Yes Yes |
| Database | Windows CE-property database | CeCreateDatabaseEx<br>CeOidCreateDatabaseEx<br>CeOpenDatabaseEx<br>CeOpenDatabaseEx (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version)<br>CloseHandle<br>CeCloseHandle (RAPI version) | Yes<br>Yes<br>Yes<br>Yes |
| Database enumerator | Enumerates Windows CE property databases | CeFindFirstDatabase<br>CeFindFirstDatabase (RAPI version)<br>CeFindAllDatabases (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version)<br>CloseHandle<br>CeCloseHandle (RAPI version) | Yes<br>Yes<br>Yes<br>Yes |
| Device context | Connects graphics devices, including the display screen, printers, bitmaps, and metafiles | CreateDC<br>CreateCompatibleDC<br>GetDC<br>BeginPaint | DeleteDC<br>DeleteDC<br>ReleaseDC<br>EndPaint | Yes<br>Yes<br>Yes<br>Yes |
| Dialog box | Modeless and modal dialog boxes | CreateDialog<br>CreateDialogIndirect<br>CreateDialogIndirectParam<br>CreateDialogParam<br>DialogBox<br>DialogBoxIndirect<br>DialogBoxIndirectParam<br>DialogBoxParam | DestroyWindow<br>DestroyWindow<br>DestroyWindow<br>DestroyWindow<br>EndDialog<br>EndDialog<br>EndDialog<br>EndDialog | Yes<br>Yes<br>Yes<br>Yes<br>Yes<br>Yes<br>Yes<br>Yes |
| Event | Win32 synchronization object | CreateEvent | CloseHandle | Yes |
| File (and device) | Connection to file in file system, to installable stream-interface drivers, and to devices (COM1: port) | CreateFile<br>CeCreateFile (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version) | Yes<br>Yes |
| File enumerator | Enumerates files and directories | FindFirstFile<br>CeFindFirstFile (RAPI version)<br>CeFindAllFiles (RAPI version) | FindClose<br>CeFindClose (RAPI version)<br>CeRapiFreeBuffer (RAPI version) | Yes<br>Yes<br>Yes |
| File-mapping object | Maps the contents of a file to memory; also supports sharing memory between processes | CreateFileForMapping CreateFileMapping | CloseHandle CloseHandle | Yes Yes |
| Font | Used to draw text | CreateFontIndirect AddFontResource | DeleteObject RemoveFontResource | Yes Yes |
| FTP file handle | Connection to a remote file for reading or writing | FtpOpenFile | InternetCloseHandle | Yes |
| GDI stock object | Built-in set of fonts, pens, and brushes. | GetStockObject | N/A | No |
| Hook | A mechanism for intercepting message traffic (present but not documented in Windows CE) | SetWindowsHookEx | UnhookWindowsHookEx | Yes |
| HTTP connection | Creates a connection to a server using the HTTP protocol | HttpOpenRequest | InternetCloseHandle | Yes |
| Icon | Created from two bitmap masks, an AND mask and an XOR mask | CreateIcon<br>LoadIcon | DestroyIcon<br>DestroyIcon | Yes<br>Yes |
| Library | Also called dynamic link library (DLL). DLLs provide the foundation for both native and managed programming interfaces | LoadLibrary<br>LoadLibraryEx | FreeLibrary<br>FreeLibrary | Yes<br>Yes |
| Memory: component | Functions support allocations shared between COM/ActiveX components | CoTaskMemAlloc<br>CoTaskMemRealloc | CoTaskMemFree<br>CoTaskMemFree | Yes<br>Yes |
| Memory: heap | A Windows CE process can contain one or more heaps | LocalAlloc<br>malloc | LocalFree<br>free | Yes<br>Yes |
| Memory: page | Functions allocate pages; are the foundation for all other allocators | VirtualAlloc MapViewOfFile | VirtualFree UnmapViewOfFile | Yes Yes |
| Menu | Two types of menus: program menus and pop-up menus | CreateMenu CreatePopupMenu LoadMenu | DestroyMenu DestroyMenu | No No No No |
| Metafile | A mechanism to record and play back GDI drawing calls (present but not documented in Windows CE) | CreateEnhMetaFile | DeleteEnhMetaFile | Yes |
| Mutex | A type of Win32 synchronization object | CreateMutex | CloseHandle | Yes |
| Palette | Colorizable for use with bitmaps and for updating the set of colors displayed by a device | CreatePalette | DeleteObject | Yes |
| Pen | Used for drawing lines | CreatePen CreatePenIndirect | DeleteObject DeleteObject | Yes Yes |
| Process | Operating system process--maximum process of 32 in Windows CE. Closing a process handle does not terminate the process | CreateProcess<br>CeCreateProcess (RAPI version) | CloseHandle<br>CeCloseHandle (RAPI version) | Yes |
| RAPI connection | Links a desktop program to a Windows CE smart device | CeRapiInit<br>CeRapiInitEx | CeRapiUninit<br>CeRapiUninit | Yes<br>Yes |
| Region | Defines the clipping areas for graphical output | CreateRectRgn<br>CreateRectRgnIndirect | DeleteObject<br>DeleteObject | Yes<br>Yes |
| Registry key | Needed to access the registry (see Chapter 11) | RegOpenKeyEx<br>RegCreateKeyEx | RegCloseKey | Yes |
| Resource | A read-only data object mapped to a program's address space; these functions access native resources, not managed resources | FindResource<br>LoadResource | N/A<br>N/A | No<br>No |
| Semaphore | A type of Win32 synchronization object | CreateSemaphore | CloseHandle | Yes |
| Socket | Part of a network API | socket | closesocket | Yes |
| String resource | Native string tables support localized strings and delayed loading of string data | LoadString | N/A | No |
| Thread | The unit of scheduling in the operating system; after starting a thread, must close handle to allow object cleanup | CreateThread | CloseHandle | Yes |
| Timer | Low-resolution timer oriented to the user interface | SetTimer | KillTimer * | No |
| Window | Visible user interface object; dialog box, dialog box control, and so on | CreateWindow CreateWindowEx | DestroyWindow DestroyWindow | Yes Yes |
