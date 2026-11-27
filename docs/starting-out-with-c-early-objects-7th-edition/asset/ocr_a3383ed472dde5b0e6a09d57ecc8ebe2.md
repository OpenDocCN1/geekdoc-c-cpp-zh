The first line the statement is executed, it invokes the draw function on a Rectangle object, while the second time, it invokes the draw function on a rectangle object. Because the two functions are in different classes, they can coexist.

Remember the following points about abstract base classes and pure virtual functions:

+   - When a class contains a pure virtual function, it is an abstract base class.
+   - Abstract base classes cannot be instantiated.
+   - Pure virtual functions are declared with = 0 notation, and have no body, or definition.
+   - Pure virtual functions must be overridden in derived classes that need to be instantiated.

# Checkpoint

+   15.1 Explain the difference between static binding and dynamic binding.
+   15.2 Are virtual functions statically bound or dynamically bound?
+   15.3 What will the following program display?

```
```cpp
#include <iostream>
using namespace std;
class First
{
public:
    int a;
    First(int x = 1) { a = x; }
    int getA() { return a; }
};
class Second : public First
{
private:
    int b;
public:
    Second(int y = 0) : First(y)
    {
        b = y;
    }
    int getB() { return b; }
};
int main()
{
    First object1;
    Second object2;
}
```
```