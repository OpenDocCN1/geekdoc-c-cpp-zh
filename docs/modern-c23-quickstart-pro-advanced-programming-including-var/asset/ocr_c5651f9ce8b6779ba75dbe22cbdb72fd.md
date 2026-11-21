One of the most significant advantages of using file descriptors is the ability to control how files are accessed, and by passing different flags to the open() system call, you can dictate how the file should behave during I/O operations. For example, you can open files in read-only, write-only, or read-write modes.

The other concept, Non-blocking I/O means that when you attempt to read from or write to a file (or socket), the operation will not cause your program to wait if the data is not immediately available. Instead, the system returns immediately, allowing your program to continue executing other tasks. The file descriptors allow you to perform non-blocking I/O operations for performance-sensitive applications like networking servers or applications that require real-time responsiveness.

To understand better, we will modify our earlier example to demonstrate how to open a file in non-blocking mode:

```
#include

#include

#include

int main() {

// Open the file in read-only and non-blocking mode
```