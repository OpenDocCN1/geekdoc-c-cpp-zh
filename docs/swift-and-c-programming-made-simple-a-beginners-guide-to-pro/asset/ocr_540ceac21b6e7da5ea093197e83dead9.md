```
return 0;
}
...
```

In this example, we create an `ofstream` object named `outputFile` and open a file named "example.txt" for writing using the `open()` method. After performing file operations, we close the file using the `close()` method.

# ## Writing to a File

To write data to a file, we use the output file stream (`ofstream`) and the insertion operator (`<<`) to write data to the file. Here's an example:

```
```cpp
#include <fstream>

int main() {
    std::ofstream outputFile;
    outputFile.open("example.txt"); // Open a file for writing

    outputFile << "Hello, World!" << std::endl; // Write data
    to the file

    outputFile.close(); // Close the file
}
```
```