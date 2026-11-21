number of bytes successfully read, and the buffer is then printed to display
the file's contents.

Similarly, writing to a file using a file descriptor is just as straightforward.
Following is a sample program that demonstrates how to write data to a
file:

```
#include
#include
#include

int main() {
    // Open the file in write-only mode (create the file if it doesn't exist)
    int fd = open("output.txt", O_WRONLY | O_CREAT, 0644);

    if (fd == -1) {
        std::cerr << "Failed to open file for writing" << std::endl;
        return 1;
    }
}
```