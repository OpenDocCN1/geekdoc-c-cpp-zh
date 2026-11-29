# The C++ Language Tutorial

But more important than this prefix, is the <char> specialization parameter after the class template name. This specialization parameter itself identifies the type for which we are going to declare a template class specialization

(char). Notice the differences between the generic class template and the specialization:

```
template <class T> class mycontainer {
... };
template <> class mycontainer <char> {
... };
```

The first line is the generic template, and the second one is the specialization.

When we declare specializations for a template class, we must also define all its members, even those exactly equal to the generic template class, because there is no “inheritance” of members from the generic template to the specialization.

# Non-type parameters for templates

Besides the template arguments that are preceded by the class or typename keywords , which represent types,

templates can also have regular typed parameters, similar to those found in functions. As an example, have a look

at this class template that is used to contain sequences of elements:

```
// sequence template100
#include <iostream>3.1416
using namespace std;
template <class T, int N>
class mysequence {
T memblock [N];
```