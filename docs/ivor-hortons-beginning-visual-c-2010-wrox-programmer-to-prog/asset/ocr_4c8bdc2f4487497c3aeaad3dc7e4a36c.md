TRY, THROW, and CATCH in the index. These are macros defined within MFC that were created before the exception handling was implemented in the C++ language. They mimic the operation of try, throw, and catch in the C++ language, but the language facilities for exception handling really render these obsolete, so you should not use them. They are, however, still there for two reasons. There are large numbers of programs still around that use these macros, and it is important to ensure that, as far as possible, old code still compiles. Also, most of the MFC that throws exceptions was implemented in terms of these macros. In any event, any new programs should use the try, throw, and catch keywords in C++ because they work with the MFC.

There is one slight anomaly you need to keep in mind when you use MFC functions that throw exceptions. The MFC functions that throw exceptions generally throw exceptions of class types — you will find out about class types before you get to use the MFC. Even though the exception that an MFC function throws is of a given class type — CDBException, say — you need to catch the exception as a pointer, not as the type of the exception. So, with the exception thrown being of type CDBException, the type that appears as the catch block parameter is CDBException*.

# HANDLING MEMORY ALLOCATION ERRORS

When you used the operator new to allocate memory for our variables (as you saw in Chapters 4 and 5), you ignored the possibility that the memory might not be allocated. If the memory isn't allocated, an exception is thrown that results in the termination of the program. Ignoring this exception is quite acceptable in most situations because having no memory left is usually a terminal condition for a program that you can usually do nothing about. However, there can be circumstances where you might be able to do something about it if you had the chance, or you might want to report the problem in your own way. In this situation, you can catch the exception that the new operator throws. Let's contrive an example to show this happening.

# TRY IT OUT Catching an Exception Thrown by the new Operator

The exception that the new operator throws when memory cannot be allocated is of type bad_alloc. bad_alloc is a class type defined in the new standard header file, so you'll need a #include directive for that. Here's the code:

![](bbox=[0.05, 0.69, 0.1, 0.75])

```
// Ex6_06.cpp
// Catching an exception thrown by new
#include<iostream>
#include<cstdlib> // For bad_alloc type
using std::bad_alloc;
using std::cout;
using std::endl;

int main()
{
   char* pdata(nullptr);
   size_t count(~static_cast<size_t>(0)/2);
   try
```