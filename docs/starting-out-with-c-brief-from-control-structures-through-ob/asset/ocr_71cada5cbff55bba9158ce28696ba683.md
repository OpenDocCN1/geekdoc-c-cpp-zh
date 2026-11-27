# Program 15-16 (continued)

```
// Display the number of remaining hours.
cout << "The student " << student.getName()
     << " needs to take " << student.getRemainingHours()
     << " more hours to graduate.\n";

return 0;
}
```

# Program Output

The student Jennifer Haynes needs to take 48 more hours to graduate.

Remember the following points about abstract base classes and pure virtual functions:

+   * When a class contains a pure virtual function, it is an abstract base class.
+   * Pure virtual functions are declared with the = 0 notation.
+   * Abstract base classes cannot be instantiated.
+   * Pure virtual functions have no body, or definition, in the base class.
+   * A pure virtual function *must* be overridden at some point in a derived class in order for it to become nonabstract.

# Checkpoint

+   15.9 Explain the difference between overloading a function and redefining a function.
+   15.10 Explain the difference between static binding and dynamic binding.
+   15.11 Are virtual functions statically bound or dynamically bound?
+   15.12 What will the following program display?

```
#include <iostream>
using namespace std;

class First
{
protected:
   int a;
public:
   First(int x = 1)
      { a = x; }

   int getVal()
      { return a; }
};

class Second : public First
{
private:
   int b;
public:
   Second(int y = 5)
      { b = y; }

   int getVal()
      { return b; }
};
```