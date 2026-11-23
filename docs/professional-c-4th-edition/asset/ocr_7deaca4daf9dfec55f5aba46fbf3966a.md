```
CopyAndSwap& CopyAndSwap::operator=(const CopyAndSwap& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }

    auto copy(rhs); // Do all the work in a temporary instance
    swap(*this, copy); // Commit the work with only non-throwing operations
    return *this;
}
```

Consult Chapter 9 for a more detailed discussion.

# ...Throw and Catch Exceptions

If you've been working on a team that doesn't use exceptions (for shame!) or if you've gotten used to Java-style exceptions, the C++ syntax may escape you. Here's a refresher that uses the built-in exception class std::runtime_error. In most large programs, you will write your own exception classes.

```
#include <stdexcept>
#include <iostream>

void throwIf(bool throwIt)
{
    if (throwIt) {
        throw std::runtime_error("Here's my exception");
    }
}

int main()
{
    try {
        throwIf(false); // doesn't throw
        throwIf(true); // throws
    } catch (const std::runtime_error& e) {
        std::cerr << "Caught exception: " << e.what() << std::endl;
        return 1;
    }

    return 0;
}
```

Chapter 14 discusses exceptions in more detail.

# ...Read from a File

Complete details for file input are included in Chapter 13. Here is a quick sample program for file reading basics. This program reads its own source code and outputs it one token at a time:

```
#include <iostream>
#include <fstream>
#include <string>
```