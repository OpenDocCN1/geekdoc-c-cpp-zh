If the program is using the get function simply to hold the screen until the [Enter] key is pressed and does not need to store the character, the function can also be called like this:

```
cin.get();
```

Program 3-24 illustrates all three ways to use the get function.

# Program 3-24

```
// This program demonstrates three ways
// to use cin.get() to pause a program.
// by Gaddis
#include <iostream>
using namespace std;
int main()
{
    char ch;
    cout << "This program has paused. Press Enter to continue.";
    cin.get(ch);
    cout << "It has paused a second time. Please press Enter again.";
    cin.get(ch);
    cout << "It has paused a third time. Please press Enter again.";
    cin.get(ch);
    cout << "Thank you!";
    return 0;
}
```

Program Output with Example Input Shown in Bold

![](bbox=[0.05, 0.6, 0.8, 0.7])

# Mixing cin >> and cin.get

Mixing cin >> with cin.get can cause an annoying and hard-to-find problem. For example, look at the following code segment. The lines are numbered for reference.

```
1 char ch;
2 integer variable
// Define a
// define as
```