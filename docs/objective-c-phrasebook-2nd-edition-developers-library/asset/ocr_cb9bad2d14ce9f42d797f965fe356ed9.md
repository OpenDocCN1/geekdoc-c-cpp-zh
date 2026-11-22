For small files, you can just use the version that wraps the read() call and reads a copy of the file's data into memory. For larger files, you may wish to use +dataWithContentsOfMappedFile:.

The advantage of the latter approach is that it interacts very well with the operating system's virtual memory subsystem. If you run out of physical memory, you don't need to allocate swap space for evicting pages that contain data from a mapped file; you can just discard them and read them back in the next time they are accessed.

This is very useful if you are on a platform with very little memory and no virtual memory. The iPhones before the 3GS, for example, only have 128MB of RAM, and none of them have any swap space. If you read a 4MB file into memory, you have used up a large chunk of the space available to your application.

If, in contrast, you create a mapped data object representing the file, the system will read in the data in 4KB chunks, as it's needed, and evict it when it is no longer required. If you run out of memory when creating a new object, for example, the kernel will evict the mapped file from memory to make space. It can't do this if you had read the file, so it would just run out of memory and kill your application.

If you only want to read a bit of a file at a time, you should use NSFileHandle. This class wraps a file descriptor and implements Objective-C