```
int fd = open("example.txt", O_RDONLY | O_NONBLOCK);

// Check if the file descriptor is valid
if (fd == -1) {
    std::cerr << "Failed to open file in non-blocking mode" << std::endl;
    return 1;
}

std::cout << "File opened in non-blocking mode with file descriptor: " << fd << std::endl;

// Perform non-blocking operations with the file descriptor (e.g., read, write)

// Close the file descriptor
if (close(fd) == -1) {
    std::cerr << "Failed to close file descriptor" << std::endl;
    return 1;
}
```