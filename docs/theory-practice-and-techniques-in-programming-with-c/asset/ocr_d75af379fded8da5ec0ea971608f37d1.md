```
// C++ program to demonstrate Implementation
// of Inheritance
#include <bits/stdc++.h>
using namespace std;

// Base Class
class Parent {
public:
    int id_p;
};

// Sub class inheriting from Base Class(Parent)
class Child : public Parent {
public:
    int id_c;
};

// main function
int main()
{
    Child obj1;

    // An object of class child has all data members
    // and member functions of class parent
    obj1.id_c = 7;
    obj1.id_p = 91;
    cout << "Child id is "<< obj1.id_c << endl;
    cout << "Parent id is "<< obj1.id_p << endl;

    return 0;
}
```

# Output:

```
Child id is 7
Parent id is 91
```

In the above program the ‘Child’ class is publicly inherited from the ‘Parent’ class so the public data members of the class ‘Parent’ will also be inherited by the class ‘Child’.

# Modes of Inheritance

+   - Public mode: If we derive a sub class from a public base class. Then the public member of the base class will become public in the derived class and protected members of the base class will become protected in derived class. Private members of the base class will never get inherited in sub class.
+   - Protected mode: If we derive a sub class from a Protected base class. Then both public member and protected members of the base class will become protected in derived class. Private members of the base class will never get inherited in sub class.
+   - Private mode: If we derive a sub class from a Private base class. Then