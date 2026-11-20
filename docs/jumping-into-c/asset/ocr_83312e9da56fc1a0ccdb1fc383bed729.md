![](bbox=[0.1, 0.08, 0.66, 0.29])

# Step 3: Move shared functions into their new files

Now you can move your shared declarations into a new file, Shared.h, and your shared implementation into Shared.cpp. At the same time, you will need to include "Shared.h" from Orig.cpp. You can continue to call the shared functions, since all of the declarations are in Shared.h. You will need to set it up so that when you build orig.cpp, it will also link with the object file Shared.obj. We'll cover that detail below.

![](bbox=[0.1, 0.43, 0.91, 0.64])

# Going through an example

Here's a small program with generic linked list code that happens to be written inside of the file Orig.cpp. We're going to take this code, and split it into a header file and source file that can be reused.

```
orig.cpp

#include <iostream>
using namespace std;
struct Node
{
    Node *p_next;
    int value;
};
```