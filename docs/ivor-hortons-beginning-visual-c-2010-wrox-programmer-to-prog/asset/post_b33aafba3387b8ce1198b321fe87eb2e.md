
This code is unnecessarily messy anyway; using the library function strcat() to concatenate a string is much better than using strcpy(), as it renders all this pointer modification unnecessary. You should rewrite the statement as:

```
strcat(pName, " "); // Append a space
```

Of course, the subsequent statement also needs to be changed to:

```
return strcat(pName, pSurname); // Append second name and return total
```

With these changes you can recompile and give it another go. The program appears to run satisfactorily, as you can see from the output:

Name constructor called.
Name:getName() called.
The name is Ivor Horton.
Name:getNameLength() called.
Name:getName() called.
The name is Ivor Horton

Getting the right output does not always mean that all is well, and it certainly isn't in this case. You get the message box displayed by the debug library shown in Figure 11-15 indicating that the stack is corrupted.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_820_0.png)

### FIGURE 11-15

The following code shows where the problem lies:

```
int main(int argc, char* argv[])
{
    Name myName("Ivor", "Horton");

    // Try a single object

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

Both the shaded lines are in error. The first shaded line provides an array of 10 characters to store the name. In fact, 12 are required: 10 for the two names, one for the space, and one for '\0' at the end. The second shaded line should add 1 to the value returned by the `getNameLength()` function to allow for the `'\0'` at the end. Thus, the code in `main()` should be:

```
int main(int argc, char *argv[])
{
    Name myName("Ivor", "Horton");    // Try a single object

    // Retrieve and store the name in a local char array
    char theName[12];
    cout << "\nThe name is * " << myName.getName(theName) ;

    // Store the name in an array in the free store
    char* pName = new char[myName.getNameLength()+1];
    cout << "\nThe name is * " << myName.getName(pName);

    cout << endl;
    return 0;
}
```

There's a more serious problem in the definition `getNameLength()` member of the class. It omits to add 1 for the space between the first and second names, so the value returned is always one short. You can detect that something is wrong in the Locals window because the value for `pName` shows up in red. The definition of the `getNameLength()` function should be:

```
int Name::getNameLength() const
{
    #ifdef FUNCTION_TRACE
    // Trace function calls
    cout << "\nName::getNameLength() called.*";
    #endif
    return strlen(pFirstname)+strlen(pSurname)+1;
}
```

That's not the end of it by any means. You may have already spotted that your class still has serious errors, but press on with testing to see if they come out in the wash.

## TESTING THE EXTENDED CLASS

Based on the output, everything is working, so it's time to add the definitions for the overloaded comparison operators to the Name class. I'll assume this is a new Win32 console project, Ex11_02. To implement the comparison operators for Name objects, you can use the comparison functions declared in the casting header. Start with the "less than" operator:

```
// Less than operator
bool Name::operator<(const Name& name) const
{
    int result = strcmp(pSurname, name.pSurname);
    if(result < 0)
        return true;
    if(result == 0 && strcmp(pFirstname, name.pFirstname) < 0)
        return true;
    else
        return false;
}
```

You can now define the > operator very easily in terms of the < operator:

```
// Greater than operator
bool Name::operator>(const Name& name) const
{
    return name > *this;
}
```

For determining equal names, you use the strcmp() function from the standard library again:

```
// Equal to operator
bool Name::operator==(const Name& name) const
{
    if(strcmp(pSurname, name.pSurname) == 0 &&
       strcmp(pFirstname, name.pFirstname) == 0)
        return true;
    else
        return false;
}
```

Now you can extend the test program by creating an array of Name objects, initializing them in some arbitrary way, and then comparing the elements of the array using your comparison operators for a Name object. Here's main() along with a function, init(), to initialize a Name array:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_822_0.png)

// Ex11_02.cpp : Extending the test operation
#include <iostream>
#include "Name.h"
using namespace std;

// Function to initialize an array of random names
void init(Name* names, int count)
{
    char* firstnames[] = { "Charles", "Mary", "Arthur", "Emily", "John"};
    char* secondnames[] = { "Dickens", "Shelley", "Miller", "Bronte", "Steinbeck"};
    int firstsize = sizeof(firstnames)/sizeof(firstnames[0]);
    int secondsize = sizeof(secondnames)/sizeof(secondnames[0]);
    char* first = firstnames[0];
    char* second = secondnames[0];
    for(int i = 0 ; i<count ; i++)
    {
        if(i%2)
            first = firstnames[i%firstsize];
        else
            second = secondnames[i%secondsize];
        names[i] = Name(first, second);
    }
}

int main(int argc, char* argv[])
{
   Name myName("Ivor", "Horton");      // Try a single object

   // Retrieve and store the name in a local char array
   char theName[12];
   cout << "\nThe name is " << myName.getName(theName);
   // Store the name in an array in the free store
   char* pName = new char[myName.getNameLength()+1];
   cout << "\nThe name is " << myName.getName(pName);

   const int arraysize = 10;
   Name names[arraysize];              // Try an array

   // Initialize names
   init(names, arraysize);

   // Try out comparisons
   char* phrase = nullptr;             // Stores a comparison phrase
   char* iName = nullptr;              // Stores a complete name
   char* jName = nullptr;              // Stores a complete name

   for(int i = 0; i < arraysize ; i++)
   {
      iName = new char[names[i].getNameLength()+1]; // Array to hold first name
      for(int j = i+1 ; j<arraysize ; j++)         // with all the others
      {
         if(names[i] < names[j])
            phrase = " less than ";
         else if(names[i] > names[j])
            phrase = " greater than ";
         else if(names[i] == names[j])              // Superfluous - but it calls operator==()
            phrase = " equal to ";

         jName = new char[names[j].getNameLength()+1]; // Array to hold second name
         cout << endl << names[i].getName(iName) << " is" << phrase
              << names[j].getName(jName);
      }
   }
   cout << endl;
   return 0;
}
```

The init() function picks successive combinations of first and second names from the array of names to initialize the array Name objects. Names repeat after 25 have been generated, but you need only 10 here.

## Finding the Next Bug

The Build output includes the following message:

```
warning C4717 : Name:'operator>' : recursive on all control paths, function will
cause runtime stack overflow
```

This is a strong indication that all is not well, but let's pretend that we didn't look that closely and assume that if the program builds okay, it must run okay.

If you start the program under the control of the debugger using the Start Debugging button on the Debug toolbar it fails again. The message box shown in Figure 11-16 is displayed.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_824_0.png)

### FIGURE 11-16

The message box indicates you have exceeded the capacity of the stack memory available and if you select the Break button the Call Stack window tells you what is wrong. You have successive calls of the operator>() function so it must be calling itself, as the missed message said it would. If you look at the code, you can see why: a typo. The single line in the body of the function should be:

```
bool Name::operator>(const Name& name) const
{
    return name < *this;
}
```

You can fix that, recompile, and try again. This time it works correctly, but unfortunately the class is still defective. It has a memory leak that exhibits no symptoms here, but in another context could cause mayhem. Memory leaks are hard to detect ordinarily, but you can get some extra help from Visual C++ 2010.

## DEBUGGING DYNAMIC MEMORY

Allocating memory dynamically is a potent source of bugs, and perhaps the most common bugs in this context are memory leaks. Just to remind you, a memory leak arises when you use the new operator to allocate memory, but you never use the delete operator to free it again when you are done with it. Apart from just forgetting to delete memory that you have allocated, you should particularly be aware that non-virtual destructors in a class hierarchy can also cause the problem because they can cause the wrong destructor to be called when an object is destroyed, as you have seen. Of course, when your program ends, all the memory is freed; however, while it is running, it remains allocated to your program. Memory leaks present no obvious symptoms much of the time, maybe never in some cases, but memory leaks are detrimental to the performance of your machine because memory is being occupied to no good purpose. Sometimes, it can result in a catastrophic failure of the program when all available memory has been allocated.
