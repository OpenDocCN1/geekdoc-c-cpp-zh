This is not to say you should never use recursion. Where the problem suggests the use of recursive function calls as a solution, it can be an immensely powerful technique, greatly simplifying the code. You’ll see an example where this is the case in the next chapter.

# C++/CLI PROGRAMMING

For the most part, functions in a C++/CLI program work in exactly the same way as in a native program. Of course, you deal in handles and tracking references when programming for the CLR, not native pointers and references, and that introduces some differences. There are a few other things that are a little different, so let’s itemize them.

+   - Function parameters and return values in a CLR program can be value class types, tracking handles, tracking references, and interior pointers.
+   - When a parameter is an array, there is no need to have a separate parameter for the size of the array because C++/CLI arrays have the size built into the Length property.
+   - You cannot do address arithmetic with array parameters in a C++/CLI program as you can in a native C++ program, so you must always use array indexing.
+   - Returning a handle to memory you have allocated on the CLR heap is not a problem because the garbage collector takes care of releasing the memory when it is no longer in use.
+   - The mechanism for accepting a variable number of arguments in C++/CLI is different from the native C++ mechanism.
+   - Accessing command-line arguments in main() in a C++/CLI program is also different from the native C++ mechanism.

Let’s look at the last two differences in more detail.

# Functions Accepting a Variable Number of Arguments

The C++/CLI language provides for a variable number of arguments by allowing you to specify the parameter list as an array with the array specification preceded by an ellipsis. Here’s an example of a function with this parameter list:

```
int sum(... array<int>^ args)
{
    // Code for sum
}
```

The sum() function here accepts any number of arguments of type int. To process the arguments, you just access the elements of the array args. Because it is a CLR array, the number of elements is recorded as its Length property, so you have no problem determining the number of arguments in the body of the function. This mechanism is also an improvement over the native C++ mechanism you saw earlier because it is type-safe. The arguments clearly have to be of type int to be accepted by this function. Let’s try a variation on Ex5_11 to see the CLR mechanism working.