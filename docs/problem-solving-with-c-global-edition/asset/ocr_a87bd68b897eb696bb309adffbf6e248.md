produce anything from arbitrary line breaks to output that runs off the screen.
Notice that the \n goes inside of the quotes. In C++, going to the next line is
considered to be a special character (special symbol) and the way you spell
this special character inside a quoted string is \n, with no space between the
two symbols in \n. Although it is typed as two symbols, C++ considers \n to
be a single character that is called the new-line character.

# Include Directives and Namespaces

We have started all of our programs with the following two lines:

```
#include <iostream>
using namespace std;
```

These two lines make the library iostream available. This is the library that
includes, among other things, the definitions of cin and cout. So if your
program uses either cin or cout, you should have these two lines at the start
of the file that contains your program.

The following line is known as an include directive. It “includes” the
library iostream in your program so that you have cin and cout available:

```
#include <iostream>
```

The operators cin and cout are defined in a file named iostream and the
above include directive is equivalent to copying that named file into your
program. The second line is a bit more complicated to explain.

C++ divides names into namespaces. A namespace is a collection
of names, such as the names cin and cout. A statement that specifies a
namespace in the way illustrated by the following is called a using directive.

```
using namespace std;
```

This particular using directive says that your program is using the std
(“standard”) namespace. This means that the names you use will have the
meaning defined for them in the std namespace. In this case, the important
thing is that when names such as cin and cout were defined in iostream,
their definitions said they were in the std namespace. So to use names like
cin and cout, you need to tell the compiler you are using namespace std;

That is all you need to know (for now) about namespaces, but a brief
clarifying remark will remove some of the mystery that might surround the
use of namespace. The reason that C++ has namespaces at all is because there
are so many things to name. As a result, sometimes two or more items receive
the same name; that is, a single name can get two different definitions. To
eliminate these ambiguities, C++ divides items into collections so that no two
items in the same collection (the same namespace) have the same name.

Note that a namespace is not simply a collection of names. It is a body of
C++ code that specifies the meaning of some names, such as some definitions
and/or declarations. The function of namespaces is to divide all the C++ name