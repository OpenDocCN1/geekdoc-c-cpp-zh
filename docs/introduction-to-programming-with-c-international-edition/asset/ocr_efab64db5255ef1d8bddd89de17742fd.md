15.4 True or false? When invoking a constructor from a derived class, its base class's no-arg constructor is always invoked.

15.5 What is the printout of running the program in (a)? What problem arises in compiling the program in (b)?

```
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent()
    {
        cout << "Parent's no-arg constructor is invoked";
    }
};
class Child: public Parent
{
};
int main()
{
    Child c;
    return 0;
}
```

```
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent(int x)
    {
    }
};
class Child: public Parent
{
};
int main()
{
    Child c;
    return 0;
}
```

15.6 Show the output of the following code:

```
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent()
    {
        cout << "Parent's no-arg constructor is invoked" << endl;
    }
    ~Parent()
    {
        cout << "Parent's destructor is invoked" << endl;
    }
};
class Child: public Parent
{
public:
    Child()
```