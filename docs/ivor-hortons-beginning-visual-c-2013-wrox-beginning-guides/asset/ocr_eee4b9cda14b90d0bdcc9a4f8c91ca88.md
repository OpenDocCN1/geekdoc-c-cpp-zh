Another property that variables have is scope. The scope of a variable is that part of your program over which the variable name is valid. Within a variable’s scope, you can legally refer to it, either to set its value or to use it in an expression. Outside of the scope of a variable, you cannot refer to its name — any attempt to do so will cause a compiler error. Note that a variable may still exist outside of its scope, even though you cannot refer to it. You will see examples of this a little later in this discussion.

All the variables that you have declared up to now have had automatic storage duration, and are therefore called automatic variables. Let’s take a closer look at these first.

# Automatic Variables

The variables that you have declared so far have been declared within a block — that is, within the extent of a pair of braces. These are automatic variables and have local scope or block scope. An automatic variable is “in scope” from the point at which it is declared until the end of the block containing its declaration. The space that an automatic variable occupies is allocated in a memory area called the stack that is set aside specifically for this purpose. The default size for the stack is 1 MB, which is adequate for most purposes. If this is insufficient, you can increase the stack by adding a /STACK or /F compiler command-line option for the project to a value of your choosing. You can also set the stack size as a linker property.

An automatic variable is created when it is defined and space for it is allocated on the stack; it automatically ceases to exist at the end of the block containing its definition. This will be at the closing brace matching the first opening brace that precedes the declaration of the variable. Every time a block of statements containing a declaration for an automatic variable is executed, the variable is re-created, and if you specified an initial value for it, it will be reinitialized each time. When an automatic variable dies, its memory on the stack is freed for use by other automatic variables. Let’s look at an example demonstrating some of what I’ve discussed so far about scope.

# TRY IT OUT Automatic Variables

The following example shows the effect of scope on automatic variables:

```
```cpp
// Ex2_07.cpp
// Demonstrating variable scope
#include <iostream>
using std::cout;
using std::endl;

int main()
{                                  // Function scope starts here
   int count1 (10);
   int count1 (50);
   cout << endl
        << "Value of outer count1 = " << count1
        << endl;
   {                              // New scope starts here...
      int count1 (20);            // This hides the outer count1
```
```