```
ostream& operator<<( ostream& o, const Y& y )
{
    // ... uses Z in the implementation ...
    return o;
}

Y operator+( const Y& y, int i )
{
    // ... uses another operator+() in the implementation...
    return result;
}

int f( const deque<int>& d )
{ // ...
}
```

Note that the using-declarations inside x.cpp had better come after all #include directives, otherwise they may introduce name conflicts into other header files depending on the order in which they're #included. In particular, uses of x.h's operator+() might end up being ambiguous depending on what other operator+() functions are visible, which depends on which standard headers happen to be included before or after the using declaration.

I sometimes encounter people who, even in their .cpp files, like to eschew "using" entirely and explicitly qualify every standard name. I don't recommend doing this, because it's a lot of extra work that normally doesn't deliver any real advantage.

# A Not-So-Good Long-Term Solution

In contrast, one often-proposed solution is actually dangerous. This bad long-term "solution" proposes to put all the project's code into its own namespace (which is not objectionable in itself, but isn't as useful as one might think) and write the using-declarations or using-directives in the headers (which unintentionally opens a gaping door for potential problems). The reason some people have proposed this method is that it requires less typing than some other namespace-migration methods:

```
// Example 40-3(c): Bad long-term solution
// (or, Why to never write using-declarations
// in headers, even within a namespace)
//
//--- file x.h ---
#include "y.h"        // defines MyProject::Y and adds
                     // using-declarations/directives
                     // in namespace MyProject
#include <deque>
#include <iosfwd>
```