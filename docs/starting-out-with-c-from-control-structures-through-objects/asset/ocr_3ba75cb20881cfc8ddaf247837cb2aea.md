```
try
{
    doSomethingElse();
}
catch(exception1)
{
    throw; // Rethrow the exception
}
catch(exception3)
// Code to handle exception 3
}
```

When the first catch block catches exception1, the throw statement simply throws the exception again. The catch block in the outer try/catch construct will then handle the exception.

# Handling the bad_alloc Exception

Recall from Chapter 9 that when the new operator fails to allocate memory, an exception is thrown. Now that you've seen how to handle exceptions, you can write code that determines whether the new operator was successful.

When the new operator fails to allocate memory, C++ throws a bad_alloc exception. The bad_alloc exception type is defined in the new header file, so any program that attempts to catch exception should have the following directive:

```
#include <new>
```

The bad_alloc exception is in the std namespace, so be sure to have the using namespace std; statement in your code as well.

Here is the general format of a try/catch construct that catches the bad_alloc exception:

```
try
{
    // Code that uses the new operator
}
catch ( bad_alloc
{
    // Code that responds to the error
}
```

Program 16-6 shows an example. The program uses the new operator to allocate a 10,000-element array of doubles. If the new operator fails, an error message is displayed.

# Program 16-6

```
1 // This program demonstrates the bad_alloc exception.
2 #include <iostream>
3 #include <new> // Needed for bad_alloc
4 using namespace std;
5
```