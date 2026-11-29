```
// C++ program to explain
// Single inheritance
Multiple inheritance
using namespace std;

// base class
class Vehicle {
public:
Vehicle()
{
cout << "This is a Vehicle" << endl;
}
};

// sub class derived from two base classes
class Car: public Vehicle{
};

// main function
int main()
{

// creating object of sub class will
// invoke the constructor of base classes
Car obj;
return 0;
}
```

Output:

This is a vehicle

Multiple Inheritance: Multiple Inheritance is a feature of C++ where a class can inherit from more than one classes. i.e one sub class is inherited from more than one base classes.

![](bbox=[0.26, 0.58, 0.74, 0.65])

Syntax:

```
class subclass_name : access_mode base_class1, access_mode base_class2, ....
{
//body of subclass
};
```

Here, the number of base classes will be separated by a comma (‘,’) and access mode for every base class must be specified.