TABLE B.1: Windows API Objects and Object Support Functions (Continued)

| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
|---|---|---|---|---|
| File-mapping object | Maps the contents of a file to memory; also supports sharing memory between processes | CreateFileForMapping<br>CreateFileMapping | CloseHandle<br>CloseHandle | Yes<br>Yes |
| Font | Used to draw text | CreateFontIndirect<br>AddFontResource | DeleteObject<br>RemoveFontResource | Yes<br>Yes |
| FTP file handle | Connection to a remote file for reading or writing | FtpOpenFile | InternetCloseHandle | Yes |
| GDI stock object | Built-in set of fonts, pens, and brushes. | GetStockObject | N/A | No |
| Hook | A mechanism for intercepting message traffic (present but not documented in Windows CE) | SetWindowsHookEx | UnhookWindowsHookEx | Yes |
| HTTP connection | Creates a connection to a server using the HTTP protocol | HttpOpenRequest | InternetCloseHandle | Yes |