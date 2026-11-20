# Static Member Functions

+   - sometimes want to have member function that does not operate on objects of class

+   - member function of class that does not operate on object of class (i.e., has no this variable) called **static member function**

+   - to make member function static, declare using **static** qualifier

+   - example:

```
```cpp
class Widget {
public:
    // ...
    // convert degrees to radians
    static double degToRad(double deg)
    {return (M_PI / 180.0) * deg;}
private:
    // ...
};

void func() {
    Widget x; double rad;
    rad = Widget::degToRad(45.0);
    rad = x.degToRad(45.0); // x is ignored
}
```
```