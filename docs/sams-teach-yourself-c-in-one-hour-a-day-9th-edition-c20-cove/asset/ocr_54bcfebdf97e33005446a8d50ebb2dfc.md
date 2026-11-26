(Ends without crashing, regardless of user input.)

# Analysis

Minor restructuring has made the code safer for all combinations of user input. Note that the pointer is initialized to a valid memory address during declaration in Line 10. Here you use const to ensure that while the data being pointed to can be modified, the pointer value (that is, the address contained) remains fixed and unchangeable. You also initialize the Boolean value being pointed to, to true in Line 11. This data initialization adds not to the stability of the program but to the reliability of the output. These steps ensure that the pointer is valid for the rest of the program, and it is safely deleted in Line 19, for every combination of user input.

# Checking Whether an Allocation Request Using new Succeeded

In the code to this point, we have assumed that new will return a valid pointer to a block of memory. Indeed, new usually succeeds unless the application asks for an unusually large amount of memory or the system is in such a critical state that it has no memory to spare. There are applications that need to make requests for large chunks of memory (for example, database applications). Therefore, C++ provides you with two possible methods to ensure that your pointer is valid before you use it. The default method—one that we have been using thus far—is to use exceptions wherever unsuccessful allocations result in an exception of the type std::bad_alloc to be thrown. An exception results in the execution of the application being disrupted, and unless you have programmed an exception handler, the application ends rather inelegantly, with the error message “unhandled exception.”

Exceptions are explained in detail in Lesson 28, “Exception Handling.” Listing 8.15 gives you a sneak peek of how exception handling can be used to check for failed memory allocation requests. Don’t be too worried if exception handling seems overwhelming at this stage: It’s mentioned here only for the sake of completeness of the topic of memory allocation. You can revisit this sample after reading Lesson 28.

# Input

# Listing 8.15 Handling Exceptions and Exiting Gracefully When new Fails

```
0: #include <iostream>
1: using namespace std;
2:
3: // remove the try-catch block to see this application crash
4: int main()
5: {
6:   try
7:   {
8:     // Request a LOT of memory!
9:     int* pointsToManyNums = new int [0x1fffffff];
10:    // Use the allocated memory
11:
```