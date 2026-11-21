```
```cpp
// Buffer to hold the data

char buffer[10];

// Fill the buffer with the value 0xAA (just for demonstration purposes)

memset(buffer, 0xAA, sizeof(buffer));

// Write the buffer to the file

ssize_t bytesWritten = write(fd, buffer, sizeof(buffer));

if (bytesWritten == -1) {

    std::cerr << "Failed to write to file" << std::endl;

    close(fd);

    return 1;

}

std::cout << "Wrote " << bytesWritten << " bytes to the file." << std::endl;

// Set the file offset to the beginning of the file

lseek(fd, 0, SEEK_SET);
```
```