This program produces output like the following:

```
What is your name? Rogers Cadenhead
What is your quest? Time-based C++ tutelage
What is the airspeed velocity of an unladen
swallow? I don't know-- aagh!
Name: Rogers Cadenhead
Quest: Time-based C++ tutelage
Velocity: I don't know-- aagh!
```

Line 10 calls the method getLine() of cin. The buffer declared in line 9 is passed in as the first argument. The second argument is the maximum number of characters to allow as input. Because the name buffer can hold 50 characters, the argument must be 49 to allow for the terminating null. There is no need to provide a terminating character as a third argument because the default value of newline is sufficient.

The film in question, if you haven't recognized it already (or even if you did), is Monty Python and the Holy Grail. The Bridge of Death is guarded by a bridgekeeper who demands that three questions be answered correctly on penalty of being thrown off to your doom.

The correct answers, in case you run into this problem:

+   - It is Arthur, King of the Britons
+   - To seek the Holy Grail
+   - What do you mean? An African or European swallow?

# Copying Strings

C++ inherits from C a library of functions for dealing with strings. This library can be incorporated in a program by including the header file string.h:
#include <string.h>

Among the many functions provided are two for copying one string into another: strcpy() and strnpy().

The strcpy() function copies the entire contents of one string into a designated buffer, as demonstrated by the StringCopier program in Listing 7.4.

# LISTING 7.4 The Full Text of StringCopier.cpp

```
1: #include <iostream>
2: #include <string.h>
3: int main()
```