Output:

20

When a function is declared as `const`, it can be called on any type of object. Non-`const` functions can only be called by non-`const` objects.

For example the following program has compiler errors.

```
```cpp
#include<iostream>
using namespace std;

class Test {
    int value;
public:
    Test(int v = 0) {value = v;}
    int getValue() {return value;}
};

int main() {
    const Test t;
    cout<<t.getValue();
    return 0;
}
```
```

Output:
passing `const Test` as `this` argument of `int Test::getValue()` discards qualifiers