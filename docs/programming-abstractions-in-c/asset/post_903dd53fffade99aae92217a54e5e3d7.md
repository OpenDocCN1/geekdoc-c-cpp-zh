
as *interface boilerplate*, which is a patterned set of lines that appears in every interface. In this interface, the boilerplate consists of the `#ifndef` and `#define` lines at the beginning of the interface and the matching `#endif` line at the end. These lines make sure that the compiler doesn't compile the same interface twice. The `#ifndef` directive checks whether the `_error_h` symbol has been defined. When the compiler reads this interface for the first time, the answer is no. The next line, however, defines that symbol. Thus, if the compiler is later asked to read the same interface, the `_error_h` symbol will already be defined, and the compiler will skip over the contents of the interface this time around. This book uses the convention of checking for a symbol that begins with an underscore followed by the name of the interface file after replacing the dot with a second underscore.

The prototype for `error`, however, looks slightly different when it appears in interface form. The parameter declaration now uses the type name `std::string` to indicate that `string` comes from the `std` namespace. Interfaces are typically read before the `using namespace std` line and therefore cannot use identifiers from that namespace without explicitly including the `std::` qualifier.

The `error.cpp` implementation appears in Figure 2-5. Comments in the implementation are intended for programmers responsible for maintaining the library and are often less extensive than those in the interface. Here, the body of the error function is all of two lines long, and the purpose of each of those lines is instantly recognizable to any C++ programmer.

**FIGURE 2-5 Implementation of the error library**

```
/*
 * File: error.cpp
 *
 * This file implements the error.h interface.
 */
#include <iostream>
#include <cstdlib>
#include "error.h"
using namespace std;

/*
 * Implementation notes: error
 *
 * This function writes out the error message to the cerr stream and
 * then exits the program. The EXIT_FAILURE constant is defined in
 * <cstdlib> to represent a standard failure code.
 */
void error(string msg) {
   cerr << msg << endl;
   exit(EXIT_FAILURE);
}
```

## Exporting types

The error.h interface described in the preceding section exports a single function and nothing else. Most of the interfaces you will use in C++ also export data types. Most of these types will be classes, which are the foundation of the object-oriented type system that C++ provides. Given that you won't learn how to define your own classes until Chapter 6, it is premature to introduce class-based examples at this point in the text. What does make sense is to create an interface that exports one of the enumerated types introduced in Chapter 1, such as the Direction type used to encode the four standard compass points:

```
enum Direction { NORTH, EAST, SOUTH, WEST };
```

The simplest approach to making this type accessible through a library interface would be to write a direction.h interface that contained only this line along with the usual interface boilerplate. If you were to adopt that strategy, you wouldn't need to supply an implementation at all.

It is more useful, however, to have this interface export some simple functions for working with Direction values. For example, it would be useful to export the directionToString function defined on page 40, which returns the name of a direction given the enumerated value. For some of the programs that appear later in this book, it will be useful to have functions leftFrom and rightFrom that return the Direction value that results from turning 90 degrees in the specified direction, so that, for example, leftFrom(NORTH) would return WEST. If you add these functions to the direction.h interface, you will also need to supply a direction.cpp file to implement those functions. Those files appear in Figures 2-6 and 2-7.

The implementations of leftFrom and rightFrom require some subtlety that is worth a little explanation. While C++ lets you freely convert an enumerated value to an integer, conversions in the opposite direction—from an integer to the corresponding value of an enumerated type—require a type cast. This fact is illustrated by the implementation of rightFrom, which looks like this:

```
Direction rightFrom(Direction dir) {
    return Direction((dir + 1) % 4);
}
```

**FIGURE 2-6 Interface for the direction library**

```cpp
/*
 * File: direction.h
 *
 * This interface exports an enumerated type called Direction whose
 * elements are the four compass points: NORTH, EAST, SOUTH, and WEST.
 */

#ifndef _direction_h
#define _direction_h

#include <string>

/*
 * Type: Direction
 *
 * This enumerated type is used to represent the four compass directions.
 */

enum Direction { NORTH, EAST, SOUTH, WEST };

/*
 * Function: leftFrom
 * Usage: Direction newdir = leftFrom(dir);
 * ------------------------------
 * Returns the direction that is to the left of the argument.
 * For example, leftFrom(NORTH) returns WEST.
 */

Direction leftFrom(Direction dir);

/*
 * Function: rightFrom
 * Usage: Direction newdir = rightFrom(dir);
 * ------------------------------
 * Returns the direction that is to the right of the argument.
 * For example, rightFrom(NORTH) returns EAST.
 */

Direction rightFrom(Direction dir);

/*
 * Function: directionToString
 * Usage: string str = directionToString(dir);
 * ------------------------------
 * Returns the name of the direction as a string.
 */

std::string directionToString(Direction dir);

#endif
```

**FIGURE 2-7 Implementation of the direction library**

```
/*
 * File: direction.cpp
 *
 * This file implements the direction.h interface.
 */
#include <string>
#include "direction.h"
using namespace std;
/*
 * Implementation notes: leftFrom, rightFrom
 *
 * These functions use the remainder operator to cycle through the
 * internal values of the enumeration type. Note that the leftFrom
 * function cannot subtract 1 from the direction because the result
 * might then be negative; adding 3 achieves the same effect but
 * ensures that the values remain positive.
 */
Direction leftFrom(Direction dir) {
    return Direction((dir + 3) % 4);
}
Direction rightFrom(Direction dir) {
    return Direction((dir + 1) % 4);
}
/*
 * Implementation notes: directionToString
 *
 * Most C++ compilers require the default clause to make sure that this
 * function always returns a string, even if the direction is not one
 * of the legal values.
 */
string directionToString(Direction dir) {
    switch (dir) {
    case NORTH: return "NORTH";
    case EAST: return "EAST";
    case SOUTH: return "SOUTH";
    case WEST: return "WEST";
    default: return "???";
    }
}
```

The arithmetic operators in the expression

```
(dir + 1) % 4
```

automatically convert the Direction value to its underlying representation as an integer: 0 for NORTH, 1 for EAST, 2 for SOUTH, and 3 for WEST. Turning right from one of these compass points corresponds to adding one to the underlying value, with the exception of turning right from WEST, when it is necessary to cycle back to the value 0 to indicate the direction NORTH. As is so often the case in situations that involve cyclical structures, using the % operator eliminates the need for special-case testing. Before it returns, however, the function must use a type cast to convert the result of the arithmetic expression to the Direction value that rightFrom is defined to return.

As a cautionary reminder about the dangers of using % with negative numbers, the leftFrom function cannot be defined as

```
Direction leftFrom(Direction dir) {
    return Direction((dir - 1) % 4);
}
```

![](img/0b1a45d6f24e03accf8c3b950de16661_94_0.png)

The problem with this implementation arises when you call leftFrom(NORTH). When dir has the value NORTH, the expression

```
(dir - 1) % 4
```

has the value -1 on most machines, which is not a legal Direction. Fortunately, it is easy to fix the problem by coding leftFrom like this:

```
Direction leftFrom(Direction dir) {
    return Direction((dir + 3) % 4);
}
```

## Exporting constant definitions

In addition to functions and types, interfaces often export constant definitions so that several clients can share that constant without redefining it in every source file. If, for example, you are writing programs that involve geometrical calculations, it is useful to have a definition of the mathematical constant π, which, given the usual conventions for constants, would presumably be named PI. If you declare PI as a constant in the fashion introduced in Chapter 1, you would write

```
const double PI = 3.14159265358979323846;
```

In C++, constants written in this form are private to the source file that contains them and cannot be exported through an interface. To export the constant PI, you need to add the keyword extern to both its definition and the prototype declaration in the interface. This strategy is illustrated by the gmath.h interface in Figure 2-8, which exports PI along with some simple functions that simplify working with angles in degrees. The corresponding implementation appears in Figure 2-9.
