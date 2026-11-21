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

# Using Memory-Mapped I/O

Memory-mapped I/O (MMIO) is another advanced technique used for
efficient data transfer. MMIO maps the contents of a file or a portion of a
file directly into the process's memory space. This allows you to access
file data as if it were part of memory, bypassing the need for explicit read
or write system calls.

MMIO is particularly useful for working with large files or datasets, as it
avoids the need to load the entire file into memory and instead loads pages
on demand. It also reduces the overhead of multiple system calls, as you
access the file through regular memory access.