```
// This program has constants and a variable.
#include <iostream>
using namespace std;
int main()
{
    const int apples = 20;
    // ...
    cout << "On Sunday we sold " << apples << " bushels of apples. " << endl;
    cout << "On Monday we sold " << apples << " bushels of apples. " << endl;
    return 0;
}
```

```
Program Output
On Sunday we sold 20 bushels of apples.
On Monday we sold 20 bushels of apples.
```

Of course, the variable is apples. Table 2-3 lists the constants found in the program.

| Integer Constants | String Literals |
| :--- | :--- |
| 20 | "On Sunday we sold " |
| 15 | "On Monday we sold " |
| 0 | " bushels of apples. " |

What are constants used for? As you can see from Program 2-8, they are commonly used to store known values in variables and to display messages on the screen.

# Checkpoint

2.6 Which of the following are legal C++ assignment statements?

+   - a. a = 7;
+   - b. 7 = a;
+   - c. 7 = 7;

2.7 List all the variables and constants that