# ADT

A data type is called an abstract data type (abbreviated ADT) if the programmers who use the type do not have access to the details of how the values and operations are implemented. All the classes that you define should be ADTs. An ADT class is a class that is defined following good programming practices that separate the interface and implementation of the class. (Any nonmember basic operations for the class such as overloaded operators are considered part of the ADT, even though they may not be officially part of the class definition.)

# CASE STUDY DigitalTime—A Class Compiled Separately

Display 12.1 contains the interface file for an ADT class called DigitalTime. DigitalTime is a class whose values are times of day, such as 9:30. Only the public members of the class are part of the interface. The private members are part of the implementation, even though they are in the interface file. The label private warns you that these private members are not part of the public interface. Everything that a programmer needs to know in order to use the ADT DigitalTime is explained in the comment at the start of the file and in the comments in the public section of the class definition. This interface tells the programmer how to use the two versions of the member function named advance, the constructors, and the overloaded operators =, >>, and <<. The member function named advance, the overloaded operators, and the assignment statement are the only ways that a programmer can manipulate objects and values of this class. As noted in the comment at the top of the interface file, this ADT class uses 24-hour notation, so, for instance, 1:30 PM is input and output as 13:30. This and the other details you must know in order to effectively use the class DigitalTime are included in the comments given with the member functions.

We have placed the interface in a file named dtime.h. The suffix h indicates that this is a header file. An interface file is always a header file and therefore always ends with the suffix h. Any program that uses the class DigitalTime must contain an include directive like the following, which names this file:

```
#include "dtime.h"
```

When you write an include directive, you must indicate whether the header file is a predefined header file that is provided for you or is a header file that you wrote. If the header file is predefined, write the header file name in angular brackets, like <iostream>. If the header file is one that you wrote, then write the header file name in quotes, like "dtime.h". This distinction tells the compiler where to look for the header file. If the header file name is