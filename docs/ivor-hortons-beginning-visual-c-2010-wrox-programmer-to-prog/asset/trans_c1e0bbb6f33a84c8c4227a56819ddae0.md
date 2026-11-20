

```cpp
// Name.h - Definition of the Name class
#pragma once

// Class defining a person's name
class Name
{
public:
    Name();                                     // Default constructor
    Name(const char* pFirst, const char* pSecond);  // Constructor

    char* getName(char* pName) const;           // Get the complete name
    size_t getNameLength() const;               // Get the complete name length

    // Comparison operators for names
    bool operator==(const Name& name) const;
    bool operator>(const Name& name) const;

private:
    char* pFirstname;
    char* pSurname;
};
```

code snippet Name.h

You can now add a Name.cpp file to the project to hold the definitions for the member functions of Name. The constructor definitions are shown here:

```cpp
// Name.cpp - Implementation of the Name class
#include "Name.h"                               // Name class definitions
#include "DebugStuff.h"                         // Debugging code control
#include <cstring>                              // For C-style string functions
#include <cassert>                              // For assertions
#include <iostream>
using namespace std;

// Default constructor
Name::Name()
{
#ifdef CONSTRUCTOR_TRACE
    // Trace constructor calls
    cerr << "\nDefault constructor called.";
#endif
    pFirstname = pSurname = "\0";
}

// Constructor
Name::Name(const char* pFirst, const char* pSecond) :
    pFirstname(pFirst), pSurname(pSecond)
{
    // Verify that arguments are not null
    assert(pFirst);
    assert(pSecond);

#ifdef CONSTRUCTOR_TRACE
    // Trace constructor calls
    cout << "\nName constructor called.";
#endif
}
```

Of course, you don't particularly want to have Name objects that have null pointers as members, so the default constructor assigns empty strings for the names. You have used your own debug control symbol, CONSTRUCTOR_TRACE, to control output that traces constructor calls. You will add the definition of this symbol to the DebugStuff.h header a little later. You could put anything at all as debug code here, such as displaying argument values, but it is usually best to keep it as simple as your debugging requirements allow; otherwise, your debug code may introduce further bugs. Here you just identify the constructor when it is called.

You have two assertions in the constructor to check for null pointers being passed as arguments. You could have combined these into one, but by using a separate assertion for each argument, you can identify which pointer is null (unless they both are, of course).

You might also want to check that the strings are not empty in an application by counting the characters prior to the terminating '\0', for instance. However, you should not use an assertion to flag this. This sort of thing could arise as a result of user input, so ordinary program checking code should be added to deal with errors that may arise in the normal course of events. It is important to recognize the difference between bugs (errors in the code) and error conditions that can be expected to arise during normal operation of a program. The constructor should never be passed a null pointer, but a zero length name could easily arise under normal operating conditions (from keyboard input, for example). In this case it would probably be better if the code reading the names were to check for this before calling the Name class constructor. You want errors that arise during normal use of a program to be handled within the release version of the code.

The getName() function requires the caller to supply the address of an array that accommodates the name:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_813_0.png)

```cpp
// Return a complete name as a string containing first name, space, surname
// The argument must be the address of a char array sufficient to hold the name
char * Name::getName(char * pName) const
{
    assert(pName);                    // Verify non-null argument

#ifdef FUNCTION_TRACE
    // Trace function calls
    cout << "\n" << __FUNCTION__ << " called.";
#endif

    strcpy(pName, pFirstname);        // copy first name
    pName[strlen(pName)] = ' ';       // Append a space

    // Append second name and return total
    return strcpy(pName+strlen(pName)+1, pSurname);
}
```

Here you have an assertion to check that the pointer argument passed is not null. Note that you have no way to check that the pointer is to an array with sufficient space to hold the entire name. You must rely on the calling function to do that. You also have debug code to trace when the function is called. This uses the __FUNCTION__ preprocessor macro that is automatically replaced by the name of the function in which it appears. Note that the macro name has two underline characters at each end. Having a record of the complete sequence of calls up to the point where catastrophe strikes can sometimes provide valuable insights as to why and how the problem arose.

The getNameLength() member is a helper function that enables the user of a Name object to determine how much space must be allocated to accommodate a complete name:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_814_0.png)

```cpp
// Returns the total length of a name
size_t Name::getNameLength() const
{
#ifdef FUNCTION_TRACE
    // Trace function calls
    cout << "\n" << __FUNCTION__ << " called.";
#endif
    return strlen(pFirstname)+strlen(pSurname);
}
```

*code snippet Name.cpp*

A function that intends to call getName() is able use the value returned by getNameLength() to determine how much space is needed to accommodate a complete name. You also have trace code in this member function.

In the interests of developing the class incrementally, you can omit the definitions for the overloaded comparison operators. Definitions are only required for member functions that you actually use in your program, and in your initial test program you need keep it very simple.

You can define the preprocessor symbols that control whether or not the debug code is executed in the DebugStuff.h header:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_814_1.png)

```cpp
// DebugStuff.h - Debugging control
#pragma once

#ifdef _DEBUG

#define CONSTRUCTOR_TRACE    // Output constructor call trace
#define FUNCTION_TRACE       // Trace function calls

#endif
```

*code snippet DebugStuff.h*

Your control symbols are defined only if _DEBUG is defined, so none of the debug code is included in a release version of the program.

You can now try out the Name class with the following main() function:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_814_2.png)

```cpp
// Ex11_01.cpp : Including debug code in a program
#include <iostream>
using namespace std;
#include "Name.h"

int main(int argc, char* argv[])
{
   Name myName("Ivor", "Horton");      // Try a single object

   // Retrieve and store the name in a local char array
   char theName[10];
   cout << "\nThe name is " << myName.getName(theName);

   // Store the name in an array in the free store
   char* pName = new char[myName.getNameLength()];
   cout << "\nThe name is " << myName.getName(pName);
   cout << endl;
   return 0;
}
```

code snippet Ex11_01.cpp

Now that all the code has been entered, double-checked, and is completely correct, all you have to do is run it to make sure. Hardly seems necessary.

## How It Works

Well, it doesn't — it doesn't even compile, does it? The major problem is the `Name` constructor. The parameters are `const`, as they should be, but the data members are not. You could declare the data members as `const`, but anyway, you should be copying the name strings, not just copying the pointers. Amend the constructor definition to:

```cpp
// Constructor
Name::Name(const char* pFirst, const char* pSecond)
{
   // Verify that arguments are not null
   assert(pFirst);
   assert(pSecond);

#if defined CONSTRUCTOR_TRACE
   // Trace constructor calls
   cout << "\nName constructor called.";
#endif

   pFirstname = new char[strlen(pFirst)+1];
   strcpy(pFirstname, pFirst);
   pSurname = new char[strlen(pSecond)+1];
   strcpy(pSurname, pSecond);
}
```

Now you are copying the strings so you should be okay now, shouldn't you?

When you recompile the program there are some warnings about the `strcpy()` function being deprecated because it's much better to use `strcpy_s()` but `strcpy()` does work so ignore these in

