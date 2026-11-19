```
int outer, inner;

outer = 0;
while (outer < 2) {
    inner = 0;
    while (inner < 3) {
        cout << outer << " " << inner
             << endl;
        inner++;
    }
    outer++;
}
```

| 0 | 0 |
| 0 | 1 |
| 0 | 2 |
| 1 | 0 |
| 1 | 1 |
| 1 | 2 |

nestedLoopEx1.cpp

```
// Nested Loop Example 1
#include <iostream>
int main () {
    int outer, inner;

    outer = 5;
    while (outer <= 10) {
        inner = 3;
        while (inner >= 1) {
            cout << inner << " " << outer << " ";
            cout << inner + outer << endl;
            inner--;
        }
        outer++;
    }

    return 0;
}
```