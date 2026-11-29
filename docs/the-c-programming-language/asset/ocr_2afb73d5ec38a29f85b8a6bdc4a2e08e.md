The language does not require any explicit user action to achieve template instantiation. However, it does provide two mechanisms to help the user take control when needed. The need sometimes arises from a wish to

+   - optimize the compile-and-link process by eliminating redundant replicated instantiations, or

+   - know exactly which point of instantiation is used to eliminate surprises from complicated name-binding contexts.

An explicit instantiation request (often simply called an explicit instantiation) is a declaration of a specialization prefaced by the keyword template (not an followed by <>):

```
```cpp
template class vector<int>;            // class
template int & vector<int>::operator[]();  // member function
template int convert<int,double>(double);   // nonmember function
```
```

A template declaration starts with template<, whereas plain template starts an instantiation request. Note that template prefixes a complete declaration; just stating a name is not sufficient:

```
```cpp
template vector<int>::operator();    // syntax error
template convert<int,double>;        // syntax error
```
```

As in template function calls, the template arguments that can be deduced from the function arguments can be omitted ($23.5.1). For example:

```
```cpp
template int convert<int,double>(double);  // OK (redundant)
template int convert<>(double);             // OK
```
```

When a class template is explicitly instantiated, every member function is also instantiated.

The link time and recompilation efficiency impact of instantiation requests can be significant. I have seen examples in which bundling most template instantiations into a single compilation unit cut the compile time from a number of hours to the equivalent number of minutes.

It is an error to have two definitions for the same specialization. It does not matter if such multiple specializations are user-defined ($25.3), implicitly generated ($23.2.2), or explicitly requested. However, a compiler is not required to diagnose multiple instantiations in separate compilation units. This allows a smart implementation to ignore redundant instantiations and thereby avoid problems related to composition of programs from libraries using explicit instantiation. However, implementations are not required to be smart. Users of "less smart" implementations must avoid multiple instantiations. The worst that will happen if they don't is that their program won't link; there will be no silent changes of meaning.

To complement explicit instantiation requests, the language provides explicit requests not to instantiate (usually called extern templates). The obvious use is to have one explicit instantiation for a specialization and use extern templates for its use in other translation units. This mirrors the classical use of one definition and many declarations ($15.2.3). For example:

```
```cpp
#include "MyVector.h"
extern template class MyVector<int>;   // suppresses implicit instantiation
                                        // explicitly instantiate elsewhere
```
```