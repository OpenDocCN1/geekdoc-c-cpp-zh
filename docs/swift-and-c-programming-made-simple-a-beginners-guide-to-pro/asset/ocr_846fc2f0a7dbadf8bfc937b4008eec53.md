```
```cpp
// File operations

outputFile.close(); // Close the file

return 0;
}
...```
```

In this example, we open the file "example.txt" for writing and append data to it using the `std::ios::out | std::ios::app` file mode.

# ## File Pointers

File pointers keep track of the current position in a file during reading or writing operations. The current position determines where the next operation will occur. The file pointer can be adjusted using the `seekg()` and `seekp()` methods. Here's an example:

```
```cpp
...cpp
#include <fstream>

int main() {
 std::fstream file;
 file.open("example.txt", std::ios::in | std::ios::out); // Open a file for reading and writing```
```