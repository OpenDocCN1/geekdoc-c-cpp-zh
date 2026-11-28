which is executed a number of different times in the loop

```
for (int j = 0; j < NUM_SHAPES; j++)
{
    shapeArray[j]->draw();
}
```

The first time the statement is executed, it invokes the draw function on a hexagon object, while the second time, it invokes the draw function on a rectangle object. Because the two draw functions are in different classes, they produce different behavior.

Remember the following points about abstract base classes and pure virtual functions:

+   - When a class contains a pure virtual function, it is an abstract base class.
+   - Abstract base classes cannot be instantiated.
+   - Pure virtual functions are declared with the = 0 notation, and have no body, or definition.
+   - Pure virtual functions *must* be overridden in derived classes that need to be instantiated.

# Checkpoint

+   15.1 Explain the difference between static binding and dynamic binding.
+   15.2 Are virtual functions statically bound or dynamically bound?
+   15.3 What will the following program display?

```
#include <iostream>
using namespace std;
class First
{
    protected:
        int a;
    public:
        First(int x = 1) { a = x; }
        int getVal() const { return a; }
};
class Second : public First
{
    private:
        int b;
    public:
        Second(int y = 5) { b = y; }
        int getVal() const { return b; }
};
int main()
{
    First object1;
    Second object2;
    cout << object1.getVal() << endl;
    cout << object2.getVal() << endl;
    return 0;
}
```

+   15.4 What will the following program display?

```
#include <iostream>
using namespace std;
class First
```