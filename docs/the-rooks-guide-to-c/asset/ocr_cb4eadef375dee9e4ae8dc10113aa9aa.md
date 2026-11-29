`cin.fail()` function in a conditional statement. Look at the following code:

```
```c
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    int y = 0;
    
    cout << "Please enter a value for x: " << endl;
    cin >> x;
    if (cin.fail())
    {
        cout << "That is not a valid data type!";
    }
}
```
```

This introduction to `cin` statements is only the beginning. They will get slightly more complicated after we introduce `strings`, arrays, and overloaded operators.

# 6.1 Review Questions

+   Which of the following numbered lines of code are proper `cin` statements?

```
```c
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    int y = 0;
    cout << "Please enter a value for x: ";
    cin << x; // #1
    cin >> x; // #2
    cin >> x // #3
    cin x; // #4
    cin << x; // #5
    x >> cin; // #6
    return 0;
}
```
```

+   Must you always use `cin` with `cout`? Why or why not?

+   What is the redirect operator, and how is it used to process user input?

+   Can you use `cin` to store a value in a variable that already has a value?