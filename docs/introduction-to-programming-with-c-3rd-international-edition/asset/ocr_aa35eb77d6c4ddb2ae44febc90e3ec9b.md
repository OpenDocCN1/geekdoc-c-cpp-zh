```
```cpp
class A
{
public:
    A()
    {
        s = "John";
    }
} string s;

class B
{
public:
    B()
    {
        k = 4;
    };
} int k;

int main()
{
    A a;
    cout << a.s << endl;
    B b;
    cout << b.k << endl;

    return 0;
}
```
```

# 10.23 What is wrong in the following code?

```
```cpp
#include <iostream>
#include <string>
using namespace std;

class A
{
public:
    A() { };
    string s("abc");
};

int main()
{
    A a;
    cout << a.s << endl;

    return 0;
}
```
```

# 10.24 What is wrong in the following code?

```
```cpp
#include <iostream>
#include <string>
using namespace std;
class A
```
```