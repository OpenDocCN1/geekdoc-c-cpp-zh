```
// Modify the byte and write it back

byte = 0xFF; // Change the value to 0xFF

lseek(fd, 5, SEEK_SET); // Move back to the 5th byte

if (write(fd, &byte, 1) == -1) {

    std::cerr << "Failed to write byte" << std::endl;

    close(fd);

    return 1;

}

std::cout << "Modified byte at position 5." << std::endl;

// Close the file descriptor

close(fd);

return 0;

}
```