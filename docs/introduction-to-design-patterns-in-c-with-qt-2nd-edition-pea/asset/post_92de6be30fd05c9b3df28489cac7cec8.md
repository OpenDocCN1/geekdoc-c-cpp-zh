
## C.4.2 gdb Quickstart

Imagine you are running a program and, for some mysterious reason, it crashes.

```
[lazarus] app> ./playlistmgr
Segmentation fault
[lazarus] app>
```

When your application aborts, or crashes, it is helpful to know (as quickly as possible) exactly where it happened. You can use gdb to locate the trouble spot quickly and easily. Following is a short example of a command-line gdb session.

```
[lazarus] app> gdb playlistmgr
GNU gdb 6.3-debian
Copyright 2004 Free Software Foundation, Inc.
This GDB was configured as "i386-linux"...Using host libthread_db library "/lib/tls/libthread_db.so.1".

(gdb) r
Starting program: ftgui/app/playlistmgr
[Thread debugging using libthread_db enabled]
[New Thread -1227622176 (LWP 17021)]
QT: gdb: -nograb added to command-line options.
     Use the -dograb option to enforce grabbing.

This is a debug message

Program received signal SIGSEGV, Segmentation fault.
[Switching to Thread -1227622176 (LWP 17021)]
0xb703320 in FormDialog::createActions (this=0x80ae2a0) at formdialog.cpp:53
53             delete m_OKAction;
(gdb)
```

gdb shows you not only the filename and line number, but also the corresponding line in the source code. However, you still might want to get some context for this error. The command list shows you the surrounding source code for the current file:

```
(gdb) list
51     void FormDialog::createActions() {
52
delete m_OkAction;
delete m_CancelAction;
m_OkAction = new QAction(m_Model, m_View);
m_CancelAction = new CancelAction(m_Model, m_View);
QHBoxLayout *buttons = new QHBoxLayout[0];
(gdb)
```

"r" is the command for "run"

The command where shows you the stack trace, or how you got to that error spot:

```
(gdb) where
#0  0xb7f03320 in FormDialog::createActions (this=0x80a8e2a0) at formdialog.cpp:53
#1  0xb7f03058 in FormDialog::setModel (this=0x80a8e2a0, m_model=0x80c80d00)
    at formdialog.cpp:34
#2  0x080664d8 in SettingsDialog (this=0x80a8e2a0, parent=0x0) at settingsdialog.cpp:14
#3  0x08055f313 in MainWindow (this=0xbffffdec8) at mainwindow.cpp:42
#4  0x08066f14 in Controller (this=0xbffffdec0, argc=1, argv=0xbffffde4) at controller.cpp:25
#5  0x0805a8a4 in main (argc=1, argv=0xbffffde4) at main.cpp:7
(gdb)
```

Most open source IDEs such as Eclipse and QtCreator, use gdb under the hood. They each offer a user interface that makes certain features easier to learn and use. ccdcbug is written in Qt and designed specifically for debugging Qt applications, including QString support.

> QStrings are hard to see inside some debuggers because they are indirect pointers to Unicode data. The debugger needs to know extra things about a QString to display it properly. If you use an IDE with Qt integration installed, you should be able to see QStrings in your debugger. If you are using QtCreator and can't see them, go to the Qt settings and check if the debugging helpers can be built for the version of Qt you are using. If you are using command-line gdb, you can download kde-devel-gdb a collection of Qt helper macros from the KDE subversion repository, and put the following lines in your ~/.gdbinit file:

```
source /path/to/kde/kde-devel-gdb
define pqs
    printq4string $arg0
end
```

The pqs macro should enable you to print QStrings while you are debugging.

> **TIP**
> 
> You can use the file .gdbinit to automate the loading of a particular executable, the setting of breakpoints, and the starting up of your debugging session. Whenever you find yourself running gdb and entering the same commands repeatedly, try adding that sequence of commands to the .gdbinit in the same directory as your project.

## C.4.3 Finding Memory Errors

Memory errors are difficult to track down without the aid of a runtime analysis tool. A program that analyzes the running performance of a program is called a **profiler**. valgrind is an open source profiling tool for Linux that tracks the memory and CPU usage of your code and detects a variety of runtime errors. These include

- Memory leaks—memory that is no longer accessible but which has not been deleted
- Invalid pointer use for heap memory, such as
  - Out of bounds index
  - Mismatches between allocation and deallocation syntax (e.g., allocating with new[] but deallocating with delete)
- Use of uninitialized memory

Any of these errors can cause catastrophic results in a piece of software. Profilers can also be used for performance tuning and determining which code is responsible for slowing down a program (i.e., finding bottlenecks).

### EXAMPLE C.5 /src/debugging/wrongdelete.cpp

```
void badpointer1(int* ip, int n) {
  ip = new int[n];
  delete ip;
}

int main() {
  int* iptr;
  int num(4);
  badpointer1(iptr, num);
}
```

- 1 Wrong delete syntax.

For the output to be human readable, compile with debugging symbols (-g).

```
debugging/wrongdelete> g++ -g -Wall wrongdelete.cpp
debugging/wrongdelete> ./a.out
debugging/wrongdelete>
```

The compiler didn't complain, and even after running the program, no error behavior appears. However, memory is corrupted by this program.

Here is a (slightly abbreviated) look at valgrind's analysis of Example C.5. We have removed the process ID of the valgrind job from the beginning of each line. The process ID is, of course, different each time you run valgrind.

```
src/debugging> valgrind a.out
--3332-- DARWIN2 CPI reader: unhandled CPI instruction 0:50
--3332-- DARWIN2 CPI reader: unhandled CPI instruction 0:50
Mismatched free() / delete / delete []
 at 0x401C1CB: operator delete(void*) (vg_replace_malloc.c:246)
 by 0x80488BD: badpointer1(int*, int) (wrongdelete.cpp:3)
 by 0x80484A4: main (wrongdelete.cpp:9)
Address 0x4277028 is 0 bytes inside a block of size 16 alloc'd
 at 0x401B8FA: operator new[](unsigned) (vg_replace_malloc.c:197)
 by 0x80484AC: badpointer1(int*, int) (wrongdelete.cpp:2)
 by 0x80484F4: main (wrongdelete.cpp:9)
```

valgrind found the errors and, with debugging symbols, could point you to the location of the problem code. Example C.6 is a little more interesting because it contains memory leaks and array index errors.

### EXAMPLE C.6 src/debugging/valgrind-test.cpp

```
#include <iostream>

int badpointer2(int k) {
    int* ip = new int[3];
    ip[0] = k;
    return ip[3];
}

int main() {
    using namespace std;
    int* iptr;
    int num(4), k;
    cout << iptr[num-1] << endl;
    cout << badpointer2(k) << endl;
}
```

- 1. Out of bounds index
- 2. Memory leak: allocated memory is no longer accessible.
- 3. iptr is uninitialized.
- 4. k is uninitialized.
- 5. What is the state of iptr?
- 6. Sending uninitialized arg to function.

Running Example C.6 through valgrind shows you the exact locations of some errors:

For more details, rerun with: -v

```
--2164-- Dwarf2 CPI reader: unhandled CPI instruction 0:50
--2164-- DWARF2 CPI reader: unhandled CPI instruction 0:50
Use of uninitialised value of size 4
at 0x80486A0: main (valgrind-test.cpp:17)
68500558
```

```
Invalid read of size 4
at 0x804867C: badpointer2(int) (valgrind-test.cpp:8)
by 0x804866D: main (valgrind-test.cpp:18)
Address 0x4277034 is 0 bytes after a block of size 12 alloc'd
at 0x401BBFA: operator new[](unsigned) (vg_replace_malloc.c:197)
by 0x8048667: badpointer2(int) (valgrind-test.cpp:6)
by 0x804866D: main (valgrind-test.cpp:18)

0
```

```
ERROR SUMMARY: 2 errors from 2 contexts (suppressed: 19 from 1)
malloc/free: in use at exit: 12 bytes in 1 blocks.
malloc/free: 1 allocs, 0 frees, 12 bytes allocated.
For counts of detected errors, rerun with: -v
searching for pointers to 1 not-freed blocks.
checked 120,048 bytes.
```

```
LEAK SUMMARY:
definitely lost: 12 bytes in 1 blocks.
possibly lost: 0 bytes in 0 blocks.
still reachable: 0 bytes in 0 blocks.
suppressed: 0 bytes in 0 blocks.
Use --leak-check=full to see details of leaked memory.
```

If this is not enough information to find where the memory leak is, you can rerun valgrind with --leak-check=full. We repaired some of the errors in Example C.7.

### EXAMPLE C.7 src/debugging/valgrind-test2.cpp

```
#include <iostream>

int notSoBadPointer(int k) {
int* ip = new int[3];
ip[0] = k;
delete[] ip;
return k;
}

int main() {
using namespace std;
int* iptr;
int num[4], k[4];
cout << iptr[num-1] << endl;
cout << notSoBadPointer(k) << endl;
}
