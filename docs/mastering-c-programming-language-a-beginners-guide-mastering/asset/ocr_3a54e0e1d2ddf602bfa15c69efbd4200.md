class to be an aggregate or trivial type (or, through transitivity, a POD type).

+   • It’s also possible to use “= default” with copy constructors and destructors. For example, an empty copy function will not perform the same as a defaulting copy function (which will perform a memberwise copy of its members). It is simpler to comprehend code if the “= default” syntax is used consistently for these special member functions.

# DELETED FUNCTION

Before C++ 11, the delete operator had just one purpose: to deallocate dynamically allocated memory.

Another usage of this operator was introduced in the C++ 11 standard: To stop a member function from being used. The =delete; specifier is appended to the end of the function definition to accomplish this.

An expressly deleted function is a member function whose usage has been disallowed by using the “=delete” specifier.

This is generally done to implicit functions, though it is not restricted to them. The following are some instances of tasks where this functionality is proper:

+   • Disabling copy constructors

# Example:

```
#include <iostream>
using namespace std;
class B {
public:
```