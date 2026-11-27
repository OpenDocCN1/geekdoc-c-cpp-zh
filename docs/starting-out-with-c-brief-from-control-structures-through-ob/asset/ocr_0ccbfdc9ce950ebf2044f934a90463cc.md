```
```cpp
class BaseClass
{
public:
    BaseClass() // Constructor
    {
        cout << "This is the BaseClass constructor.\n";
    }

    ~BaseClass() // Destructor
    {
        cout << "This is the BaseClass destructor.\n";
    }
};
//****************************************************
// DerivedClass declaration *
//****************************************************

class DerivedClass : public BaseClass
{
public:
    DerivedClass() // Constructor
    {
        cout << "This is the DerivedClass constructor.\n";
    }

    ~DerivedClass() // Destructor
    {
        cout << "This is the DerivedClass destructor.\n";
    }
};
//****************************************************
// main function *
//****************************************************

int main()
{
    cout << "We will now define a DerivedClass object.\n";

    DerivedClass object;

    cout << "The program is now going to end.\n";
    return 0;
}
```
```

**Program Output**
We will now define a DerivedClass object.
This is the BaseClass constructor.
This is the DerivedClass constructor.
The program is now going to end.
This is the DerivedClass destructor.
This is the BaseClass destructor.

# Passing Arguments to Base Class Constructors

In Program 15-4, both the base class and derived class have default constructors, that are called automatically. But what if the base class's constructor takes arguments? What if there is more than one constructor in the base class? The answer to these questions is to let the derived class constructor pass arguments to the base class constructor. For example, consider the following class: