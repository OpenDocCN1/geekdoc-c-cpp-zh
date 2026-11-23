Note that this class definition shows what is possible. However, in your own class definitions, you should try to avoid having public data members. Instead, you should make them protected and provide public getter and setter methods. You should also try to minimize private data members, and instead opt for protected data members so that you don't prevent subclasses from using them. You can make the copy constructor and assignment operator private to prevent assignment and pass-by-value.

Next, here is the implementation, including the initialization of the static data member:

```
#include "Simple.h"
int Simple::sStaticInt = 0; // Initialize static data member.
Simple::Simple()
{
    // Implementation of constructor
}
Simple::~Simple()
{
    // Implementation of destructor
}
void Simple::publicMethod()
{
    // Implementation of public method
}
```

Code snippet from Simple\Simple.cpp

Note that with C++11, you can initialize sStaticInt within the class definition as explained in Chapter 6.

Chapters 6 and 7 provide all the details for writing your own classes.

# ... Subclass an Existing Class

To subclass, you declare a new class that is a public extension of another class. Here is the definition for a sample subclass called SubSimple:

```
#ifndef _subsimple_h_
#define _subsimple_h_
#include "Simple.h"
// A subclass of the Simple class
class SubSimple : public Simple
{
public:
    SubSimple(); // Constructor
    virtual ~SubSimple(); // Destructor
    virtual void publicMethod(); // Overridden method
    virtual void anotherMethod(); // Added method
};
#endif
```

Code snippet from Simple\SubSimple.h