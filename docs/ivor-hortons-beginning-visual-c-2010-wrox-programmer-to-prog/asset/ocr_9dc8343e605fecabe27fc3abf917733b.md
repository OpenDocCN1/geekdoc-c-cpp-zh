# # C++/CLI Enumerations

Enumerations in a C++/CLI program are significantly different from those in an ISO/IEC C++ program. For a start, you define an enumeration in C++/CLI like this:

```
enum class Suit{Clubs, Diamonds, Hearts, Spades};
```

This defines an enumeration type, Suit, and variables of type Suit can be assigned only one of the values defined by the enumeration — Hearts, Clubs, Diamonds, or Spades. When you refer to the constants in a C++/CLI enumeration, you must always qualify the constant you are using with the enumeration type name. For example:

```
Suit suit = Suit::Clubs;
```

This statement assigns the value Clubs from the Suit enumeration to the variable with the name suit. The :: operator that separates the type name, Suit, from the name of the enumeration constant, Clubs, is the scope resolution operator that you have seen before, and it indicates that Clubs exists within the scope of the Suit enumeration.

Note the use of the word class in the definition of the enumeration, following the enum keyword. This does not appear in the definition of an ISO/IEC C++ enumeration as you saw earlier, and it identifies the enumeration as C++/CLI. In fact, the two words combined, enum class, are a keyword in C++/CLI that is different from the two keywords, enum and class. The use of the enum class keyword gives a clue to another difference from an ISO/IEC C++ enumeration; the constants here that are defined within the enumeration — Hearts, Clubs, and so on — are objects, not simply values of a fundamental type as in the ISO/IEC C++ version. In fact, by default, they are objects of type Int32, so they each encapsulate a 32-bit integer value; however, you must cast a constant to the fundamental type int before attempting to use it as such.

> **NOTE** You can use enum struct instead of enum class when you define an enumeration. These are equivalent so it comes down to personal choice as to which you use. I will use enum class throughout.

Because a C++/CLI enumeration is a class type, you cannot define it locally, within a function, for example, so if you want to define such an enumeration for use in main(), for example, you would define it at global scope.

This is easy to see with an example.

# ## TRY IT OUT Defining a C++/CLI Enumeration

Here's a very simple example using an enumeration:

```
// Ex2_13.cpp : main project file.
// Defining and using a C++/CLI enumeration.
#include "stdafx.h"
```