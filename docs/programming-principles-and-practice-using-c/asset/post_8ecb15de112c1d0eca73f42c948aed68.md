
}
::f(4); // that's the global f(::f)

Names can be explicitly qualified by their namespace name (e.g., Foo::f(3)) or by :: (e.g., g, ::f(2)), indicating the global scope.

All names from a namespace (here, the standard library namespace, std) can be made accessible by a single namespace directive:

```
using namespace std;
```

Be restrained in the use of using directives. The notational convenience offered by a using directive is achieved at the cost of potential name clashes. In particular, avoid using directives in header files. A single name from a namespace can be made available by a namespace declaration:

```
using Foo::g;
g(2); // that's Foo's g (Foo::g)
```

For more information about namespaces, see §8.7.

## A.16 Aliases

We can define an alias for a name; that is, we can define a symbolic name that means exactly the same as what it refers to (for most uses of the name):

```
typedef int* Pint; // Pint means pointer to int
```

```
namespace Long_library_name { /* ... */ }
namespace Lib = Long_library_name; // Lib means Long_library_name
```

```
int x = 7;
int& r = x; // r means x
```

A reference (§8.5.5, §A.8.3) is a run-time mechanism, referring to objects. The typedef (§20.5, §27.3.1) and namespace aliases are compile-time mechanisms, referring to names. In particular, a typedef does not introduce a new type, just a new name for a type. For example:

```
typedef char* Pchar; // Pchar is a name for char*
Pchar p = "Define"; // OK: p is a char*
char* q = p; // OK: p and q are both char*'s
int x = strlen(p); // OK: p is a char*
```

## A.17 Preprocessor directives

Every C++ implementation includes a _preprocessor_. In principle, the preprocessor runs before the compiler proper and transforms the source code we wrote into what the compiler sees. In reality, this action is integrated into the compiler and uninteresting except when it causes problems. Every line starting with `#` is a preprocessor directive.

### A.17.1 #include

We have used the preprocessor extensively to include headers. For example:

```
#include "file.h"
```

This is a directive that tells the preprocessor to include the contents of file.h at the point of the source text where the directive occurs. For standard headers, we can also use `< ... >` instead of `" ... "`. For example:

```
#include <vector>
```

That is the recommended notation for standard header inclusion.

### A.17.2 #define

The preprocessor implements a form of character manipulation called _macro substitution_. For example, we can define a name for a character string:

```
#define FOO bar
```

Now, whenever FOO is seen, bar will be substituted:

```
int FOO = 7;
int FOOL = 9;
```

Given that, the compiler will see

```
int bar = 7;
int FOOL = 9;
```

Note that the preprocessor knows enough about C++ names not to replace the FOO that's part of FOOL.

You can also define macros that take parameters:

```
#define MAX(x,y) (((x)>(y))?(x) : (y))
```

And we can use it like this:

```
int xx = MAX(FOO+1,7);
int yy = MAX(++xx,9);
```

This will expand to

```
int xx = (((bar+1)>(7))?(bar+1) : (7));
int yy = (((++xx)>(9))?((++xx) : (9));
```

Note how the parentheses were necessary to get the right result for FOO+1. Also note that xx was incremented twice in a very non-obvious way. Macros are immensely popular – primarily because C programmers have few alternatives to using them. Common header files define thousands of macros. You have been warned!

If you must use macros, the convention is to name them using ALL CAPITAL LETTERS. No ordinary name should be in all capital letters. Don't depend on others to follow this sound advice. For example, we have found a macro called max in an otherwise reputable header file.

See also §27.8.

## Standard Library Summary

> “All complexities should,
> if possible,
> be buried out of sight.”
> 
> —David J. Wheeler

This appendix summarizes key C++ standard library facilities. The summary is selective and geared to novices who want to get an overview of the standard library facilities and explore a bit beyond the sequence of topics in the book.

- B.1 Overview
- B.1.1 Header files
- B.1.2 Namespace std
- B.1.3 Description style
- B.2 Error handling
- B.2.1 Exceptions
- B.3 Iterators
- B.3.1 Iterator model
- B.3.2 Iterator categories
- B.4 Containers
- B.4.1 Overview
- B.4.2 Member types
- B.4.3 Constructors, destructors, and assignments
- B.4.4 Iterators
- B.4.5 Element access
- B.4.6 Insert and erase operations
- B.4.7 Size and capacity
- B.4.8 Size and capacity
- B.4.9 Other operations
- B.4.10 Associative container operations
- B.5 Algorithms
- B.5.1 Nonmodifying sequence algorithms
- B.5.2 Modifying sequence algorithms
- B.5.3 Utility algorithms
- B.5.4 Sorting and searching
- B.5.5 Set algorithms
- B.5.6 Heaps
- B.5.7 Permutations
- B.5.8 min and max

- B.6 STL utilities
- B.6.1 Inserters
- B.6.2 Function objects
- B.6.3 pair
- B.7 I/O streams
- B.7.1 I/O streams hierarchy
- B.7.2 Error handling
- B.7.3 Input operations
- B.7.4 Output operations
- B.7.5 Formatting
- B.7.6 Standard manipulators
- B.8 String manipulation
- B.8.1 Character classification
- B.8.2 String
- B.8.3 Regular expression matching
- B.9 Numerics
- B.9.1 Numerical limits
- B.9.2 Standard mathematical functions
- B.9.3 Complex
- B.9.4 valarray
- B.9.5 Generalized numerical algorithms
- B.10 C standard library functions
- B.10.1 Files
- B.10.2 The printf() family
- B.10.3 C-style strings
- B.10.4 Memory
- B.10.5 Date and time
- B.10.6 Etc.
- B.11 Other libraries

## B.1 Overview

This appendix is a reference. It is not intended to be read from beginning to end like a chapter. It (more or less) systematically describes key elements of the C++ standard library. It is not a complete reference, though; it is just a summary with a few key examples. Often, you will need to look at the chapters for a more complete explanation. Note also that this summary does not attempt to equal the precision and terminology of the standard. For more information, see Stroustrup, The C++ Programming Language. The complete definition is the ISO C++ standard, but that document is not intended for or suitable for novices. Don't forget to use your online documentation.

What use is a selective (and therefore incomplete) summary? You can quickly look for a known operation or quickly scan a section to see what common operations are available. You may very well have to look elsewhere for a detailed explanation, but that’s fine: now you have a clue as to what to look for. Also, this summary contains cross-references to tutorial material in the chapters. This appendix provides a compact overview of standard library facilities. Please do not try to memorize the information here; that’s not what it is for. On the contrary, this appendix is a tool that can save you from spurious memorization.

This is a place to look for useful facilities – instead of trying to invent them yourself. Everything in the standard library (and especially everything featured in this appendix) has been useful to large groups of people. A standard library facility is almost certainly better designed, better implemented, better documented, and more portable than anything you could design and implement in a hurry. So when you can, prefer a standard library facility over “home brew.” Doing so will also make your code easier for others to understand.

If you are a sensible person, you’ll find the sheer mass of facilities intimidating. Don’t worry: ignore what you don’t need. If you are a “details person,” you’ll find much missing. However, completeness is what the expert-level guides and your online documentation offer. In either case, you’ll find much that will seem mysterious, and possibly interesting. Explore some of it!

### B.1.1 Header files

The interfaces to standard library facilities are defined in headers. The list below contains a few headers that are not part of the C++ 1998 ISO standard, but that will be part of the next standard and are widely available. The latter ones are marked “C++0x,” and their use may require installation and/or use of a namespace different from std (e.g., tr1 or boost). Use this section to gain an overview of what is available and to help guess where a facility might be defined and described:

| Header | Description |
| :--- | :--- |
| `<algorithm>` | algorithms; sort(), find(), etc. (§B.5, §21.1) |
| `<array>` | fixed-sized array (C++0x) (§20.9) |
| `<bitset>` | array of bool (§25.5.2) |
| `<deque>` | double-ended queue |
| `<functional>` | function objects (§B.6.2) |
| `<iterator>` | iterators (§B.4.4) |
| `<list>` | doubly-linked list (§B.4, §20.4) |
| `<map>` | (key,value) map and multimap (§B.4, §21.6.1–3) |
| `<memory>` | allocators for containers |
| `<queue>` | queue and priority_queue |
| `<set>` | set and multiset (§B.4, §21.6.5) |
