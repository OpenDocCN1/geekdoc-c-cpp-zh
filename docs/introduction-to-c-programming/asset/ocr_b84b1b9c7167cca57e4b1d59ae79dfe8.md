# do-while Loop Code Examples

dowhileEx1.cpp

```
// do-while Loop Example 1

#include <iostream>

int main () {
    int counter;

    cout << "do-while Loop Example 1"
         << endl << endl;

    counter = 1;
    do {
        cout << counter << endl;
        counter++;
    } while (counter <= 10);

    return 0;
}
```