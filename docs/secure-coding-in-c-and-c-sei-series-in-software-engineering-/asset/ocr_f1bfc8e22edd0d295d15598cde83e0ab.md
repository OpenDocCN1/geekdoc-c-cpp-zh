Instead of operating on `FILE` objects, the `open()` function creates an *open file description* that refers to a file and a *file descriptor* that refers to that open file description. The file descriptor is used by other I/O functions, such as `close()`, to refer to that file.

A file descriptor is a per-process, unique, nonnegative integer used to identify an open file for the purpose of file access. The value of a file descriptor is from 0 to `OPEN_MAX`. A process can have no more than `OPEN_MAX` file descriptors open simultaneously. A common exploit is to exhaust the number of available file descriptors to launch a denial-of-service (DoS) attack.

An open file description is a record of how a process or group of processes is accessing a file. A file descriptor is just an identifier or handle; it does not actually describe anything. An open file description includes the file offset, file status, and file access modes for the file. Figure 8.3 shows an example of two separate processes that are opening the same file or i-node. The information stored in the open file description is different for each process, whereas the information stored in the i-node is associated with the file and is the same for each process.

![](bbox=[0.2, 0.22, 0.8, 0.51])

On POSIX systems, streams usually contain a file descriptor. You can call the POSIX `fileno()` to get the file descriptor associated with a stream. Inversely, you can call the `fdopen()` function to associate a stream with a file descriptor. Table 8.1 summarizes the differences between the `fopen()` and `open()` functions.

| fopen() | open() |
|---|---|
| Specified by the C Standard | Specified by POSIX |
| Returns `FILE` * I/O stream | Returns `int` (file descriptor) |
| Mode specified via string | Mode specified via bitmask |
| Often calls `open()` | System call |
| Close with `fclose()` | Close with `close()` |

# File I/O in C++

C++ provides the same system calls and semantics as C, only the syntax is different. The C++ `<iostream>` library includes `<cstdio>`, which is the C++ version of `<stdio.h>`. Consequently, C++ supports all the C I/O function calls as well as `<iostream>` objects.

Instead of using `FILE` for file streams in C++, use `ifstream` for file-based input streams, `ofstream` for file-based output streams, and `iofstream` for file streams that handle both input and output. All of these classes inherit from `fstream` and operate on characters (bytes).

For wide-character I/O, using `wchar_t`, use `wifstream`, `wofstream`, `wiofstream`, and `wfstream`.