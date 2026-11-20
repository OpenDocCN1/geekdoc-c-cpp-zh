conflicts between different codes developed at different locations.
In the namespaces we can define different classes, interfaces,
structures, enumerations, templates, and value types or data types
to organize our code and create globally unique types. In a single
namespace no two contents can have the same name but different
namespaces can have the same name contents. The purpose of
the namespaces is to avoid name collisions and conflicts. For
example, if we have two classes with the same name but different
functionality then we can place each class in a separate namespace.
When we create a namespace then we can use it in the future in all
our programs and applications when we need.

To define a namespace block in a program, a keyword namespace
is used. This keyword is introduced by the ANSI/ISO committee in
C++ programming language. In ANSI standard of C++ the standard
library is defined within the namespace std. Therefore, we must
either prefix all references to the objects of C++ with the std:: or
include “using namespace std;” at the top of the program. For
example, if we are using the ostream and istream objects such as
cin, and cout etc then we use the std namespace as a prefix to the
cin and cout objects i.e. std::cin, std::cout. If we don’t want to use
the std namespace as a prefix to the cin and cout objects then we
use the “using namespace std” at the top of the program. To declare
a namespace scope within a program the following declaration is
used:

```
namespace namespace_name
{
Block of codes
Declaration of Variables, Structures, Classes, Enumerations and
Templates
}
```