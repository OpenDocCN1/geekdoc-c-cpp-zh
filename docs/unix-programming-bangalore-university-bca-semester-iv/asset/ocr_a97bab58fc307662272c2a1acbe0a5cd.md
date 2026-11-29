user program to resume based on his process scheduler heuristics. Actually, in many cases, not returning control immediately to the invoking program is a good thing, as it may take a while for the Kernel to get data from the hardware. This is especially true for I/O operations such as reading data from the network.

It is worthwhile to get familiar with the most common UNIX System Calls as they constitute the interface to the core of the operating system and permeates the programming metaphor of the overall platform (like the fork/exec pattern for instance).

# System Calls for file

+   - create(name, permissions)
+   - open(name, mode)
+   - close(fd)
+   - unlink(fd)
+   - read(fd, buffer, n_to_read)
+   - write(fd, buffer, n_to_write)
+   - lseek(fd, offset, whence)

# System Calls for process control

+   - fork()
+   - wait()
+   - exec1(), exec1p(), execv(), execvp()
+   - exit()
+   - signal(sig, handler)
+   - kill(sig, pid)

# System Calls for IPC

+   - pipe(fildes)
+   - dup(fd)

The UNIX system provides a large number of C functions as libraries. Some of these implement frequently used operations, while others are very specialised in their application.

Wise programmers will check whether a library function is available to perform a task before writing their own version. This will reduce program development time. The library functions have been tested, so they are more likely to be correct than any function which the programmer might write. This will save time when debugging the program.