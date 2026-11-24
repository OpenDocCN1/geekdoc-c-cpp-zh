```
#include <cstdlib>
int main()
{
    int alpha;
    int beta;
    using namespace std; // A using directive
    ...
    alpha = abs(beta);
    cout << alpha;
    ...
}
```

With a **using** directive, _all_ identifiers from the specified namespace are accessible, but only in the scope in which the **using** directive appears. In the preceding fragment, the **using** directive is in local scope (it's within a block), so identifiers from the **std** namespace are accessible only within **main**. Conversely, suppose we put the **using** directive outside all functions (as we have been doing), like this:

```
#include <cstdlib>
using namespace std;
int main()
{
    ...
}
```

Then the **using** directive is in global scope; consequently, identifiers from the **std** namespace are accessible globally.

Placing a **using** directive in global scope is a convenience. For example, all of the functions we write can refer to identifiers such as **abs**, **cin**, and **cout** without our having to insert a **using** directive locally in each function.

Creating global **using** directives is considered a bad idea when we are creating large, multifile programs, where programmers often use multiple libraries. Two or more libraries may, just by coincidence, use the same identifier for different purposes. Global **using** directives then lead to _name clashes_ (multiple definitions of the same identifier), because all the library identifiers are in the same global scope. (C++ programmers refer to this problem as “polluting the global namespace.”)

We continue to use global **using** directives for the **std** namespace because our programs are relatively small and, therefore, name clashes aren’t likely. Also, the identifiers in the **std** namespace are so commonly used that most C++ programmers avoid duplicating them.

Given the concept of namespace scope, we refine our description of C++ scope categories as follows: