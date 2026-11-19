```
display numberOfObjects 12 << Circle::getNumberOfObjects() << endl;
destroy pCircle1 13 delete pCircle1;
14
15
display numberOfObjects 16 cout << "Number of circle objects created: "
17 << Circle::getNumberOfObjects() << endl;
18
19 return 0;
20 }
```

![](bbox=[0.25, 0.23, 0.9, 0.28])

The program creates three `Circle` objects using the `new` operator in lines 7–9. Afterwards, `numberOfObjects` becomes 3. The program deletes a `Circle` object in line 14. After this, `numberOfObjects` becomes 2. Destructors are useful for deleting memory and other resources dynamically allocated by the object, as shown in the case study in the next section.

+   11.32 Does every class have a destructor? How is a destructor named? Can it be overloaded? Can you redefine a destructor? Can you invoke a destructor explicitly?
+   11.33 What is the output of the following code?

```
#include <iostream>
using namespace std;

class Employee
{
public:
    Employee(int id)
    {
        this->id = id;
    }

    ~Employee()
    {
        cout << "object with id " << id << " is destroyed" << endl;
    }

private:
    int id;
};

int main()
{
    Employee* e1 = new Employee(1);
    Employee* e2 = new Employee(2);
    Employee* e3 = new Employee(3);

    delete e3;
    delete e2;
    delete e1;

    return 0;
}
```