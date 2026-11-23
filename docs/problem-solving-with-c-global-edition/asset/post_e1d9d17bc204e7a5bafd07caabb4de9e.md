
advanced by hours_added hours, and then the single-argument version of advance is used to advance the time by an additional minutes_added minutes. At first this may seem strange, but it is perfectly legal. The two functions named advance are two different functions that, as far as the compiler is concerned, coincidentally happen to have the same name. The situation is no different in this regard than it would be if one of the two versions of the overloaded function advance had been called another_advance.

Now let's discuss the helping functions. The helping functions read_hour and read_minute read the input one character at a time and then convert the input to integer values that are placed in the member variables hour and minute. The functions read_hour and read_minute read the hour and minute one digit at a time, so they are reading values of type char. This is more complicated than reading the input as int values, but it allows us to perform error checking to see whether the input is correctly formed and to issue an error message if the input is not well formed. These helping functions read_hour and read_minute use another helping function named digit_to_int, which is the same as the digit_to_int function we used in our definition of the class Money in Displays 11.3. The function digit_to_int converts a digit, such as '3', to a number, such as 3.

## Reusable Components

An ADT class developed and coded into separate files is a software component that can be used again and again in a number of different programs. Reusability, such as the reusability of these ADT classes, is an important goal to strive for when designing software components. A reusable component saves effort because it does not need to be redesigned, recoded, and retested for every application. A reusable component is also likely to be more reliable than a component that is used only once—for two reasons. First, you can afford to spend more time and effort on a component if it will be used many times. Second, if the component is used again and again, it is tested again and again. Every use of a software component is a test of that component. Using a software component many times in a variety of contexts is one of the best ways to discover any remaining bugs in the software.

## Using #ifndef

We have given you a method for placing a program in three files: two for the interface and implementation of a class, and one for the application part of the program. A program can be kept in more than three files. For example, a program might use several classes, and each class might be kept in a separate pair of files.

Suppose you have a program spread across a number of files and more than one file has an include directive for a class interface file such as the following:

```
#include "dtime.h"
```

Under these circumstances, you can have files that include other files, and these other files may in turn include yet other files. This can easily lead to a situation in which a file, in effect, contains the definitions in dtime.h more than once. C++ does not allow you to define a class more than once, even if the repeated definitions are identical. Moreover, if you are using the same header file in many different projects, it becomes close to impossible to keep track of whether you included a class definition more than once. To avoid this problem, C++ provides a way of marking a section of code to say “if you have already included this stuff once before, do not include it again.” The way this is done is quite intuitive, although the notation may look a bit weird until you get used to it. We will go through an example, explaining the details as we go.

The following directive “defines” DTIME_H:

```
#define DTIME_H
```

What this means is that the compiler’s preprocessor puts DTIME_H on a list to indicate that DTIME_H has been seen. Defines is perhaps not the best word for this, since DTIME_H is not defined to mean anything but is merely put on a list. The important point is that you can use another directive to test whether or not DTIME_H has been defined and so test whether or not a section of code has already been processed. You can use any (nonkeyword) identifier in place of DTIME_H, but you will see that there are standard conventions for which identifier you should use.

The following directive tests to see whether or not DTIME_H has been defined:

```
#ifndef DTIME_H
```

If DTIME_H has already been defined, then everything between this directive and the first occurrence of the following directive is skipped:

```
#endif
```

(An equivalent way to state this, which may clarify the way the directives are spelled, is the following: If DTIME_H is not defined, then the compiler processes everything up to the next #endif. That not is why there is an n in #ifndef. This may lead you to wonder whether there is a #ifdef directive as well as a #ifndef directive. There is, and it has the obvious meaning, but we will have no occasion to use #ifdef.

Now consider the following code:

```
#ifndef DTIME_H
#define DTIME_H
<a class definition>
#endif
```

If this code is in a file named dtime.h, then no matter how many times your program contains #include "dtime.h" the class will be defined only one time. The first time #include "dtime.h" is processed, the flag DTIME_H is defined and the class is defined. Now, suppose the compiler again encounters #include "dtime.h" When the include directive is processed this second time, the directive #ifndef DTIME_H says to skip everything up to #endif and so the class is not defined again.

In Display 12.4 we have rewritten the header file dtime.h shown in Display 12.1, but this time we used these directives to prevent multiple definitions. With the version of dtime.h shown in Display 12.4, if a file contains the following include directive more than once, the class DigitalTime will still be defined only once: #include "dtime.h"

## DISPLAY 12.4 Avoiding Multiple Definitions of a Class

```cpp
//Header file dtime.h: This is the INTERFACE for the class DigitalTime.
//Values of this type are times of day. The values are input and output in
//24-hour notation, as in 9:30 for 9:30 AM and 14:45 for 2:45 PM.

#ifndef DTIME_H
#define DTIME_H

#include <iostream>
using namespace std;

class DigitalTime
{
<The definition of the class DigitalTime is the same as in Display 12.1.>
};

#endif//DTIME_H
```

You may use some other identifier in place of DTIME_H, but the normal convention is to use the name of the file written in all uppercase letters with the underscore used in place of period. You should follow this convention so that others can more easily read your code and so that you do not have to remember the flag name. This way the flag name is determined automatically and there is nothing arbitrary to remember.

These same directives can be used to skip over code in files other than header files, but we will not have occasion to use these directives except in header files.

## PROGRAMMING TIP Defining Other Libraries

You need not define a class in order to use separate compilation. If you have a collection of related functions that you want to make into a library of your own design, you can place the function declarations and accompanying comments in a header file and the function definitions in an implementation file, just as we outlined for ADT classes. After that, you can use this library in your programs the same way you would use a class that you placed in separate files.

## SELF-TEST EXERCISES

- 1. Suppose that you are defining an ADT class and that you then use this class in a program. You want to separate the class and program parts into separate files as described in this chapter. Specify whether each of the following should be placed in the interface file, implementation file, or application file:
  - a. The class definition
  - b. The declaration for a function that is to serve as an ADT operation, but that is neither a member nor a friend of the class
  - c. The declaration for an overloaded operator that is to serve as an ADT operation, but that is neither a member nor a friend of the class
  - d. The definition for a function that is to serve as an ADT operation, but that is neither a member nor a friend of the class
  - e. The definition for a friend function that is to serve as an ADT operation
  - f. The definition for a member function
  - g. The definition for an overloaded operator that is to serve as an ADT operation, but that is neither a member nor a friend of the class
  - h. The definition for an overloaded operator that is to serve as an ADT operation and that is a friend of the class
  - i. The main part of your program
