
```cpp
ssize_t bytes_read = read(fd, buffer, block_size);

if (bytes_read == -1) {

std::cerr << "Failed to read using Direct I/O" << std::endl;

free(buffer);

close(fd);

return 1;

}

std::cout << "Read " << bytes_read << " bytes using Direct I/O" << std::endl;

// Clean up

free(buffer);

close(fd);

return 0;

}
```

Here, in this example,

The file is opened with the O_DIRECT flag, which enables direct I/O.
This bypasses the operating system's buffer cache and writes or reads data
directly to/from disk.

We use posix_memalign() to ensure the buffer is aligned. The buffer is
then filled with some data (in this case, 0xAB) to demonstrate writing
with direct I/O.

Because we are bypassing the kernel cache, data is written directly to and
read directly from disk. The program demonstrates how to allocate aligned
memory, perform the operations, and clean up afterward.

This approach avoids the overhead associated with the buffer cache and is
particularly useful for high-performance applications like databases,
where the application already manages its own cache or buffering.

## Using Memory-Mapped I/O

Memory-mapped I/O (MMIO) is another advanced technique used for
efficient data transfer. MMIO maps the contents of a file or a portion of a
file directly into the process's memory space. This allows you to access
file data as if it were part of memory, bypassing the need for explicit read
or write system calls.

MMIO is particularly useful for working with large files or datasets, as it
avoids the need to load the entire file into memory and instead loads pages
on demand. It also reduces the overhead of multiple system calls, as you
access the file through regular memory access.

```cpp
#include
#include
#include // For mmap() and munmap()
#include // For close()
#include // For fstat()
int main() {
const char* filename = "mmap_test.bin";
// Open the file for reading and writing
int fd = open(filename, O_RDWR | O_CREAT, 0644);
if (fd == -1) {
std::cerr << "Failed to open file" << std::endl;
return 1;
}

// Set the file size (we will use 4KB for this example)

size_t file_size = 4096;

if (ftruncate(fd, file_size) == -1) {

std::cerr << "Failed to set file size" << std::endl;

close(fd);

return 1;

}

// Memory-map the file

void* mapped_memory = mmap(nullptr, file_size, PROT_READ |
PROT_WRITE, MAP_SHARED, fd, 0);

if (mapped_memory == MAP_FAILED) {

std::cerr << "Failed to memory-map the file" << std::endl;
close(fd);
return 1;
}

// Write data to the memory-mapped region

std::memset(mapped_memory, 0xAA, file_size);

std::cout << "Wrote to memory-mapped file using memset" <<
std::endl;

// Synchronize changes to the file

if (msync(mapped_memory, file_size, MS_SYNC) == -1) {

std::cerr << "Failed to sync changes to file" << std::endl;
}

// Read back the data

char* data = reinterpret_cast<char*>(mapped_memory);

std::cout << "First byte of mapped file: 0x" << std::hex << (int)
(unsigned char)data[0] << std::endl;

// Unmap the memory

if (munmap(mapped_memory, file_size) == -1) {

    std::cerr << "Failed to unmap memory" << std::endl;

}

// Clean up

close(fd);

return 0;

}
```

In this program,

We use mmap() to map the file into memory. This allows us to access the file as if it were part of the process's address space. The file is opened with read and write permissions, and we specify the MAP_SHARED flag, meaning that changes to the memory-mapped region are reflected in the file.

Using memset, we write data directly to the memory-mapped region. This avoids the need for explicit write() system calls, as changes to the memory region

are automatically propagated to the file.
After writing to the memory-mapped region, we use msync() to ensure
that changes are written to disk. Without it, the changes may remain in
memory until the system decides to flush them.
And, to read data from the file, we simply access the mapped memory as
we would any other memory block. This allows for fast, efficient access to
the file's contents without the overhead of I/O system calls.

Finally, we use munmap() to unmap the file and release the memory. By
mapping a file into memory, you reduce the overhead of multiple read and
write system calls and take advantage of the system's memory
management mechanisms for efficient data access.

## Zero-Copy Mechanisms

Zero-copy mechanisms aim to eliminate this overhead by minimizing the
number of times data is copied between the application and the kernel.
With zero-copy, data is transferred directly between the I/O device and the
application's memory, reducing CPU usage and improving performance.
One common use case for zero-copy is in network socket programming,
where data needs to be transferred from a file to a network socket without
copying it into the application's memory.

On Linux, the sendfile() system call is an example of a zero-copy
mechanism. It allows you to transfer data from a file descriptor directly to
a socket, bypassing the user-space memory and reducing the number of
copies.

```cpp
#include

#include

#include // For sendfile()

#include // For open(), close()

int main() {

const char* filename = "file_to_send.bin";

// Open the file to read

int input_fd = open(filename, O_RDONLY);

if (input_fd== -1) {

std::cerr << "Failed to open file" << std::endl;

return 1;

}

// Create a dummy output file (simulating a socket)

int output_fd = open("output_file.bin", O_WRONLY | O_CREAT,
0644);

if (output_fd == -1) {

std::cerr << "Failed to open output file" << std::endl;

close(input_fd);

return 1;
}

// Get the size of the input file

off_t file_size = lseek(input_fd, 0, SEEK_END);

lseek(input_fd, 0, SEEK_SET); // Reset file pointer to the beginning

// Transfer the data from the input file to the output file using sendfile()

ssize_t bytes_sent = sendfile(output_fd, input_fd, nullptr, file_size);

if (bytes_sent == -1) {
std::cerr << "Failed to send file using sendfile()" << std::endl;

close(input_fd);

close(output_fd);

return 1;
}

std::cout << "Sent " << bytes_sent << " bytes using zero-copy
sendfile()" << std::endl;

// Clean up

close(input_fd);

close(output_fd);

return 0;
}
```

In the above program, we use the sendfile() system call to transfer data
from the input file directly to the output file (or network socket). This

avoids copying the data into the application’s memory, resulting in faster,
more efficient data transfers.

All these advanced mechanisms like Direct I/O, memory-mapped I/O, and
zero-copy allow you to bypass traditional I/O layers, minimize overhead,
and achieve fast, low-latency data transfers.

## I/O Performance with Asynchronous Streams

Coroutines are introduced in C++20 and offer a more streamlined approach to asynchronous programming by allowing functions to be paused and resumed without blocking the main execution thread. These coroutines provide an elegant solution for handling asynchronous operations, such as non-blocking I/O, without the complexity of threads or callbacks. When combined with asynchronous I/O, coroutines enable us to handle I/O efficiently without halting the rest of the application.

Here in this section, we will start with the basics of coroutines and then move on to a practical demonstration of how to use them for asynchronous I/O operations.

## Coroutines Overview

At the heart of coroutines is the ability to suspend a function’s execution and later resume it. This is particularly useful in I/O operations where waiting for data to be available (whether from a file or network socket) can be time-consuming. Coroutines allow the program to continue executing other tasks while waiting for the I/O operation to complete.

In C++, a coroutine function is declared using the co_await or co_return keywords. These keywords mark points in the function where execution can be suspended and resumed. They are:
