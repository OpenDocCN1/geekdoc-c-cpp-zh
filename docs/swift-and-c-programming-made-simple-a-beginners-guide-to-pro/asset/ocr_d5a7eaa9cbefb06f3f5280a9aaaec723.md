```
while (std::getline(inputFile, line)) { // Read data from the
file line by line
    std::cout << line << std::endl; // Print the read data
}

inputFile.close(); // Close the file

return 0;
}
...
```

In this example, we open the file "example.txt" for reading using the `open()` method. We read data from the file line by line using `std::getline()`, which reads a line from the file and stores it in the `line` variable. We then print the read data using `std::cout`. Finally, we close the file using the `close()` method.

# ## Error Handling

When working with files, it is essential to handle potential errors. We can check the status of the file stream to ensure that file operations are successful. Here's an example:

```
```cpp
#include <fstream>
#include <iostream>
```
```