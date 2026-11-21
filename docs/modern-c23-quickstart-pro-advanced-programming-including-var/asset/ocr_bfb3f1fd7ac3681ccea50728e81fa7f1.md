Given below is a sample program of how sendfile() can be used for zero-copy file transfers:

```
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

```