# Figure 6-5

![](bbox=[0.26, 0.13, 0.75, 0.43])

# Checkpoint

6.1 Is the following a function header or a function call?

calcTotal();

6.2 Is the following a function header or a function call?

void showResults()

6.3 What will the output of the following program be if the user enters 10?

```cpp
#include <iostream>
using namespace std;
void func1()
{
    cout << "Able was I\n";
}
void func2()
{
    cout << "I saw Elba\n";
}
int main()
{
    int input;
    cout << "Enter a number: ";
    cin >> input;
    if (input < 10)
    {
        func1();
        func2();
    }
}
```