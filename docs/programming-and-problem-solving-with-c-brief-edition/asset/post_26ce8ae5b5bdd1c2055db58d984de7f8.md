
```
{
int alpha;
int beta;
using namespace std; // A using directive
:
alpha = abs(beta);
cout << alpha;
:
}
```

With a `using` directive, *all* identifiers from the specified namespace are accessible, but only in the scope in which the `using` directive appears. In the preceding fragment, the `using` directive is in local scope (it's within a block), so identifiers from the `std` namespace are accessible only within `main`. Conversely, suppose we put the `using` directive outside all functions (as we have been doing), like this:

```
#include <cstdlib>
using namespace std;
int main()
{
:
}
```

Then the `using` directive is in global scope; consequently, identifiers from the `std` namespace are accessible globally.

Placing a `using` directive in global scope is a convenience. For example, all of the functions we write can refer to identifiers such as `abs`, `cin`, and `cout` without our having to insert a `using` directive locally in each function.

Creating global `using` directives is considered a bad idea when we are creating large, multifile programs, where programmers often use multiple libraries. Two or more libraries may, just by coincidence, use the same identifier for different purposes. Global `using` directives then lead to *name clashes* (multiple definitions of the same identifier), because all the library identifiers are in the same global scope. (C++ programmers refer to this problem as "polluting the global namespace.")

We continue to use global `using` directives for the `std` namespace because our programs are relatively small and, therefore, name clashes aren't likely. Also, the identifiers in the `std` namespace are so commonly used that most C++ programmers avoid duplicating them.

Given the concept of namespace scope, we refine our description of C++ scope categories as follows:

- 1. **Class scope.** This term refers to the `class` data type , which we discuss in Chapter 12.
- 2. **Local scope.** The scope of an identifier declared inside a block extends from the point of declaration to the end of that block. Also, the scope of a function parameter (formal parameter) extends from the point of declaration to the end of the block that is the body of the function.
- 3. **Namespace scope.** The scope of an identifier declared in a namespace definition extends from the point of declaration to the end of the namespace body, *and* its scope includes the scope of any `using` directive specifying that namespace.
- 4. **Global (or global namespace) scope.** The scope of an identifier declared outside all namespaces, functions, and classes extends from the point of declaration to the end of the entire file containing the program code.

Note that these are general descriptions of scope categories and not scope rules. The descriptions do not account for name hiding.

- 9.1.1 If a function references a variable that is not declared in its block or its parameter list, is the reference global or local? (pp. 408–409)
- 9.1.2 What is the exception to the scope rule that dictates that a local variable or constant extends from its declaration to the end of the block in which it is declared? (p. 411)
- 9.1.3 What are the four scope categories mentioned in this section? (p. 415)

## 9.2 Lifetime of a Variable

A concept related to, but separate from, the scope of a variable is its lifetime—the period of time during program execution when an identifier actually has memory allocated to it. We have said that storage for local variables is created (allocated) at the moment control enters a function. The variables remain “alive” while the function is executing, and the storage is destroyed (deallocated) when the function exits. In contrast, the lifetime of a global variable is the same as the lifetime of the entire program. Memory is allocated only once, when the program begins executing, and is deallocated only when the entire program terminates. Observe that scope is a compile-time issue, whereas lifetime is a run-time issue.

**Lifetime** The period of time during program execution when an identifier has memory allocated to it.
**Automatic variable** A variable whose local memory is allocated and deallocated when control enters and exits the block in which it is declared
**Static variable** A variable for which memory remains allocated throughout the execution of the entire program

In C++, an automatic variable is one whose storage is allocated at block entry and deallocated at block exit. A static variable is one whose storage remains allocated for the duration of the entire program. All global variables are static variables. By default, variables declared within a block are automatic variables. However, you can use the reserved word static when you declare a local variable. If you do so, the variable is a static variable and its lifetime persists from function call to function call.

The next program contains a function that keeps track of the number of times it is called. The output is shown following the program.

```
// This program demonstrates the use of a static variable.
//
#include <iostream>
using namespace std;

void Counting();
// Function Counting prints the value of a counter
// each time it is called.

int main()
{
    for (int count = 1; count <=10; count++)
        counting();
    return 0;
}
//****************************************************
void counting()
{
    static int counter = 0; // counter is defined once, and its
    // value is not reinitialized to 0 on
    // subsequent calls to counting()
    counter++;
    cout << "count: " << counter << endl;
    // counter is not deallocated here
}
```

Here is the program's output:

![](img/2f70687b46b1c97cd2f65c31b526af4b_442_0.png)

It is usually a better idea to declare a local variable as static than to use a global variable. As for a global variable, the memory for a static variable remains allocated throughout the lifetime of the entire program. But unlike for a global variable, its local scope prevents other functions in the program from tinkering with it.

## Initializations in Declarations

One of the most common things we do in programs is first declare a variable and then, in a separate statement, assign an initial value to the variable. Here's a typical example:

```
int sum;
sum = 0;
```

As we said in Chapter 8, C++ allows you to combine these two statements. The result is known as an _initialization in a declaration_. Here we initialize `sum` as part of its declaration:

```
int sum = 0;
```

In a declaration, the expression that specifies the initial value is called an initializer. In the preceding statement, the initializer is the constant 0. Implicit type coercion takes place if the data type of the initializer differs from the data type of the variable.

An automatic variable is initialized to the specified value each time control enters the block:

```
void SomeFunc(int someParam)
{
    int i = 0;        // Initialized each time
    int n = 2 * someParam + 3; // Initialized each time
    :
}
```

In contrast, initialization of a static variable (either a global variable or a local variable explicitly declared static) occurs once only, the first time control reaches its declaration. Here's an example in which two local static variables are initialized only once (the first time the function is called):

```
void AnotherFunc(int param)
{
    static char ch = 'A';   // Initialized once only
    static int m = param + 1; // Initialized once only
    :
}
```

Although an initialization gives a variable an initial value, it is perfectly acceptable to reassign it another value during program execution.

## SOFTWARE MAINTENANCE CASE STUDY: Debug a Simple Program

MAINTENANCE TASK: Most of our maintenance problems have involved enhancing a program and then testing the changes. This time a friend came to you with a short program that just reads a file and for each line in the file prints a line number and the number of characters on the line—or at least that is what it is supposed to do. How can such a simple program not work? You agree to look at it.

The first step is to look at the input and the results, which your friend supplies. He has counted the number of characters on each line of test data: 81, 62, 60, 61, 59, 63, 64, 62, 29.

![](img/2f70687b46b1c97cd2f65c31b526af4b_443_0.png)
