**Encapsulation:** Encapsulation involves encapsulating related functionalities within a module. Functions should have a clear interface, specifying what parameters they take and what they return. This helps in isolating the internal workings of a module, making it easier to understand and modify.

```
// Encapsulation example
// Header file: shapes.h
float calculateRectangleArea(float length, float width);

// Implementation file: shapes.c
#include "shapes.h"
float calculateRectangleArea(float length, float width) {
    return length * width;
}
```

**Information Hiding:** Modules should hide their internal details from other modules. This is achieved by declaring only necessary information in the header files and keeping the implementation details within the source files. This prevents unintended interference with the module's functionality.

# *Benefits of Modular Programming in C:*

+   1. **Code Reusability:** Modular programming promotes reusability. Once you've implemented a function to perform a specific task, you can use it in multiple parts of your program or even in different projects. This reduces redundant code and makes development more efficient.
+   2. **Readability and Maintainability:** Breaking down code into smaller modules enhances code readability. Each function can be understood in isolation, making it easier to comprehend and maintain. Additionally, if a bug is found or a modification is required, developers can focus