# ## 8.1 Review Questions

+   1. Comment each line of this code:

```
```cpp
#include <iostream>

using namespace std;

int main()
{
    int time;
    cout << "Enter time \n";
    cin >> time;
    int answer = (32 * time * time) / 2;
    cout << "The distance is ";
    cout << answer;
    cout << " seconds\n";
    return 0;
}
```
```

+   2. Fix this code by removing or modifying comments so that it runs and compiles as it should.

```
```cpp
/* #include <iostream> includes the iostream */

using namespace std;

int main()
{
    int time;                    // A place to store the time
    cout << "Enter time \n";     // Ask to enter the time
    cin >> time;                 // Takes user input
    int answer = (32 * time * time) / 2; // Calculates it
    cout << "The distance is ";  // Outputs
    cout << answer;              // the distance
    cout << " seconds\n";        // in seconds
    return 0;
}
```
```

+   3. Explain the purpose of commenting. How does it help you? Why would someone else need to be able to understand your code?

+   4. Write and properly comment your own simple program.

+   5. Go back to the program you wrote from the previous question. Add further comments that explain what's happening and share the commented code