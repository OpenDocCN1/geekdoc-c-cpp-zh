The implementation:

```
#include "SubSimple.h"
SubSimple::SubSimple() : Simple()
{
    // Implementation of constructor
}

SubSimple::~SubSimple()
{
    // Implementation of destructor
}

void SubSimple::publicMethod()
{
    // Implementation of overridden method
}

void SubSimple::anotherMethod()
{
    // Implementation of added method
}
```

Code snippet from Simple\SubSimple.cpp

Consult Chapter 8 for details on inheritance techniques.

# ... Throw and Catch Exceptions

If you've been working on a team that doesn't use exceptions (for shame!) or if you've gotten used to Java-style exceptions, the C++ syntax may escape you. Here's a refresher, which uses the built-in exception class std::runtime_error. In most large programs, you will write your own exception classes.

```
#include <stdexcept>
#include <iostream>
void throwIf(bool inShouldThrow) throw (std::runtime_error)
{
    if (inShouldThrow) {
        throw std::runtime_error("Here's my exception");
    }
}

int main()
{
    try {
        throwIf(false); // doesn't throw
        throwIf(true); // throws!
    } catch (const std::runtime_error& e) {
        std::cerr << "Caught exception: " << e.what() << std::endl;
    }
    return 0;
}
```

Code snippet from Exceptions\Exceptions.cpp

Chapter 10 discusses exceptions in more detail.