```
using namespace std
{
    a
    display()
    temp
}
```

C++ provides global level namespace with the name std. All the namespaces that we create come under the global namespace.

To explicitly use the global namespace in our programs, we should include the following statement:

```
using namespace std;
```

# 22.9 Run Time Type Information (RTTI)

Suppose A is the base class for the classes B, C and D. We know that a pointer to the base type A can be made to point to an object of its any derived classes. Not only that, we can implement runtime polymorphism or late binding through the base pointer. Many a time, we may not be knowing the derived type which the base pointer points to and we may require to know it to execute some derived classes specific code during runtime. ANSI C++ has now included a new feature for the purpose called Run Time Type Information (RTTI) which enables us to know the type information of objects during runtime. It has provided a new operator namely typedef to implement this feature.

The syntax of its usage to retrieve the type of the object pointed to by the base pointer is as follows:

```
typeid (*bp).name()
```

returns the type name (class name) of the object pointed to by bp where bp is the base pointer. * bp refers to the object pointed to by it.

The following program throws more light on the usage of the operator:

```
#include <iostream.h>
class account
{
    protected:
        int accno;
        char name[20];
    public:
        virtual void get() = 0;
        virtual void display() = 0;
};

class sb_acc : public account
{
    private:
        float roi;
    public:
        void get()
```