to create a directory with the name HelloWorld at the provided path. We could have created the folder using the file explorer, but this method is much more convenient.

+   • Navigate to a Folder: All we do in this step is use the command cd followed by the location we want to navigate to, in this instance the folder we created in the previous step.

This is something we do to make our lives simpler. If we don't browse to the folder for each file we want to compile, we must provide the complete path name; but, if we are already in the folder, we only need to provide the file name.

# Putting together some C++ code

```
class HiWorld
{
public:
    void PrintHiWorld();
};
```

```
#include "HiWorld.h"
#include <iostream>
using namespace std;
void HiWorld::PrintHiWorld()
{
    std::cout << "Hi World";
}
```

```
#include "HiWorld.h"
```