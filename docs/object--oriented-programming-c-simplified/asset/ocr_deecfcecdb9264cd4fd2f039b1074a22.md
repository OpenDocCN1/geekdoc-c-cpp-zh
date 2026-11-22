| 3. | ios : app | Opening file in append mode |
| 4. | ios : trunc | File contents deleted if file already exists |
| 5. | ios : nocreate | In case file does not exist, open function will fail |
| 6. | ios : noreplace | Opens the file if file already exits |
| 7. | ios : binary | Open binary file |
| 8. | ios : ate | File pointer move to end of file on opening the file. |

A brief description of all the modes is as follows :

+   1. ios : trunc
+      If the file already exists, its contents are discarded. This mode is implied if ios : out is specified, and ios : ate, ios : app, and ios : in are not specified.
+   
+   2. ios : noreplace
+      If the file already exists, the function fails. This mode automatically opens the files for writing if file does not exist.
+   
+   3. ios : binary
+      Opens the file in binary mode (the default in text mode).
+   
+   4. ios : in
+      The files is opened for input. The original file (if it exists) will not be truncated.
+   
+   5. ios : ate
+      The function performs a seek to the end of file. When the first new byte is written to the file, it is appended to the end, but when subsequent bytes are written, they are written to the current position i.e., any where in the file.
+   
+   6. ios : app
+      The function performs a seek to the end of file. When new bytes are written to the file, they are always appended to the end, even if the position is moved with the ostream : seekp function.
+   
+   7. ios : nocreate
+      If the file does not already exist, the function fails.
+   
+   8. A file can be opened in more than one mode. Number of modes can be combined using binary OR symbol (|) as :
+      file.open("demo.txt", ios : in|ios : out|ios : binary);

```
/*PROG 12.6 READING AND WRITING THE SAME FILE IN ONE PROGRAM VER 1*/
#include <iostream.h>
#include <fstream.h>

void main( )
{
    fstream rw;
```