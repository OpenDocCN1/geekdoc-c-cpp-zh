We will be placing our Character class into the header file. We will be only be placing declarations into the header file, however. The definitions will go into their own source ( .cpp ) files. This will allow us to keep the header file neat and easy to read. To create a new source file, in the Solution Explorer , right click the project name and select Add -> New Item . Select C++ file (.cpp) and name the file Character.cpp .

![](bbox=[0.12, 0.23, 0.87, 0.62])

# Figure 4.24: Creating a Source File

In the .h file, notice the #pragma once directive. This ensures that if this header file is accidentally included more than once, the compiler will not include more than a single copy of the code in the file in which it is included.

In the Character.h file, we will place the declaration of our class along with its member functions and variables.

```
#pragma once
#include <string>
class Character
```