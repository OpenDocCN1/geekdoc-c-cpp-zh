# Program 18-2

```
// This program illustrates IntStack exception handling.
#include "intstack.h"
#include <iostream>
using namespace std;
int main()
{
    IntStack stack(5);
    int values[] = {5, 10, 15, 20, 25};
    int value;
    try
    {
        cout << "Pushing...\n";
        for (int k = 0; k < 5; k++)
        {
            cout << values[k] << " ";
            stack.push(values[k]);
        }
        cout << "\nPushing value after stack is full..";
        stack.push(30);
        cout << "\nYou should not see this!!";
        cout << endl;
    }
    catch(IntStack::Overflow)
    {
        cout << "\nAn Overflow exception occurred.\n";
    }
    return 0;
}
```

# Program Output

Pushing...
5 10 15 20 25
Pushing value after stack is full..
An Overflow exception occurred.

There is a significant difference between a stack filling up and a stack becoming empty, and between the stack overflow and stack underflow exceptions. In stack overflow, a program has a value to push on a stack, but cannot continue execution because the stack is full. There is a sense in which overflow is unexpected, because a program does not normally expect to use up every slot in the stack. On the other hand, programs are usually written to remove and process all items stored on a stack, so they do expect that the stack will eventually become empty. Indeed, most algorithms that use a stack have a loop that continues to iterate as long as the stack is not empty. This is why a stack always needs an `isEmpty` function, but does not need an `isFull` function. A well-written stack-based algorithm will normally call `isEmpty` to make sure the stack is not empty before calling `pop`.

The difference between overflow and underflow can be summarized as follows. Stack overflow in push notifies the caller that the stack has run out of resources, while stack