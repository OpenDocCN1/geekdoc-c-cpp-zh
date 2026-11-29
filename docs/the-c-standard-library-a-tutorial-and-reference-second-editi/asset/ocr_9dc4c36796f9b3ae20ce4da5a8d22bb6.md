Here, name() yields the name of the category. message() and default_error_condition() return the message and the default error condition according to the passed value (this is what the corresponding error_code member functions call). Operators == and != allow you to compare error categories.

The following category names are defined by the C++ standard library:

+   * "iostream" for I/O stream exceptions of type ios_base::failure
+   * "generic" for system exceptions of type system_error, where the value corresponds to a POSIX errno value
+   * "system" for system exceptions of type system_error, where the value does not correspond to a POSIX errno value
+   * "future" for exceptions of type future_error

For each category, global functions are provided that return the category:³

```
const error_category& generic_category() noexcept; // in <system_error>
const error_category& system_category() noexcept; // in <system_error>
const error_category& iostream_category(); // in <ios>
const error_category& future_category() noexcept; // in <future>
```

Thus, for an error category object e, you can also call the following to find out whether it is an I/O failure:

```
if (e.code().category() == std::iostream_category())
```

The following code demonstrates how to use a generic function to process (here, print) different exceptions

```
// util/exception.hpp
#include <exception>
#include <system_error>
#include <future>
#include <iostream>

template <typename T>
void processCodeException (const T& e)
{
    using namespace std;
    auto c = e.code();
    cerr << "-- category: " << c.category().name() << endl;
    cerr << "-- value: " << c.value() << endl;
    cerr << "-- msg: " << c.message() << endl;
    cerr << "-- def category: " << c.default_error_condition().category().name() << endl;
}
```

³ It's probably an oversight that iostream_category() is not declared with noexcept.