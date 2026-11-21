```
std::cerr << "Failed to read from file" << std::endl;

close(fd);

return 1;
}

// Null-terminate the buffer and print the contents

buffer[bytesRead] = '\0';

std::cout << "Read " << bytesRead << " bytes: " << buffer << std::endl;

// Close the file descriptor

close(fd);

return 0;
}
```

In the above program, we open a file and use the read() system call to read up to 128 bytes of data into a buffer. The read() function returns the