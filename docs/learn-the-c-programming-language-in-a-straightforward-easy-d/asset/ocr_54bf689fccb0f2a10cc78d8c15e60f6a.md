Here we defined our own copy constructor in which we explicitly initialized data members with other objects data members, and we print out a simple message in the console / standard output.

Please note that the default copy constructor does not correctly copy members of some types, such as pointers, arrays, etc. In order to properly make copies, we need to define our own copy logic inside the copy constructor. This is referred to as a deep copy. For pointers, for example, we need both to create a pointer and assign a value to the object it points to in our user-defined copy constructor:

```
#include <iostream>

class MyClass
{
private:
    int x;
    int* p;

public:
    MyClass(int xx, int pp)
    : x( xx ), p( new int(pp) )
    {
    }

    MyClass(const MyClass& rhs)
    : x( rhs.x ), p( new int (*rhs.p) )
```

```
{
    std::cout << "user defined copy constructor invoked.";
}

};

int main()
{
    MyClass o1{ 1, 2 };
    MyClass o2 = o1; // user defined copy constructor invoked
}
```

Here we have two constructors, one is a user-provided regular constructor, and the