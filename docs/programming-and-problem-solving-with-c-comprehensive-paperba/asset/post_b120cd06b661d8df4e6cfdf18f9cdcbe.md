
Now that we have explored the basic concept of scope, we are ready to answer the question: What exactly is a namespace? It is a mechanism by which the programmer can create a named scope. For example, the standard header file <cstdlib> contains function prototypes for several library functions, one of which is the absolute value function, abs. The declarations are contained within a namespace definition as follows:

```cpp
// In header file <cstdlib>:
namespace std
{
    :
    int abs(int);
    :
}
```

A namespace definition consists of the word namespace, then an identifier of the programmer's choice, and then the namespace body between braces. Identifiers declared within the namespace body are said to have namespace scope. Such identifiers cannot be accessed outside the body except by using one of three methods.

The first method is to use a qualified name: the name of the namespace, followed by the scope resolution operator (::), followed by the desired identifier. Here is an example:

```cpp
#include <cstdlib>
int main()
{
    int alpha;
    int beta;
    :
    alpha = std::abs(beta); // A qualified name referring to abs
    std::cout << alpha; // A qualified name referring to cout
    :
}
```

The general idea is to inform the compiler that we are referring to the abs declared in the std namespace, and not to some other abs (such as a global function named abs that we might have written ourselves).

The second method is to use a statement called a using declaration as follows:

```cpp
#include <cstdlib>
int main()
{
    int alpha;
    int beta;
    using std::abs; // A using declaration for abs
    using std::cout; // A using declaration for cout
    :
    alpha = abs(beta);
    cout << alpha;
    :
}
```

These using declarations allow the identifiers abs and cout to be used throughout the body of main as synonyms for the longer std::abs and std::cout, respectively.

2. As a general concept, namespace is another word for scope. Here we consider it as a specific C++ language feature.

The third method—one with which we are familiar—is to use a using directive (not to be confused with a using declaration):

```cpp
#include <cstdlib>
#include <iostream>
{
    int alpha;
    int beta;
    using namespace std;    // A using directive
    :
    alpha = abs(beta);
    cout << alpha;
    :
}
```

With a using directive, all identifiers from the specified namespace are accessible, but only in the scope in which the using directive appears. In the preceding fragment, the using directive is in local scope (it's within a block), so identifiers from the std namespace are accessible only within main. Conversely, suppose we put the using directive outside all functions (as we have been doing), like this:

```cpp
#include <cstdlib>
using namespace std;
int main()
{
    :
}
```

Then the using directive is in global scope; consequently, identifiers from the std namespace are accessible globally.

Placing a using directive in global scope is a convenience. For example, all of the functions we write can refer to identifiers such as abs, cin, and cout without our having to insert a using directive locally in each function.

Creating global using directives is considered a bad idea when we are creating large, multifaceted programs, where programmers often use multiple libraries. Two or more libraries may, just by coincidence, use the same identifier for different purposes. Global using directives then lead to name clashes (multiple definitions of the same identifier), because all the library identifiers are in the same global scope. (C++ programmers refer to this problem as “polluting the global namespace.”)

We continue to use global using directives for the std namespace because our programs are relatively small and, therefore, name clashes aren’t likely. Also, the identifiers in the std namespace are so commonly used that most C++ programmers avoid duplicating them.

Given the concept of namespace scope, we refine our description of C++ scope categories as follows:

- 1. Class scope. This term refers to the class data type, which we discuss in Chapter 12.
- 2. Local scope. The scope of an identifier declared inside a block extends from the point of declaration to the end of that block. Also, the scope of a function parameter (formal parameter) extends from the point of declaration to the end of the block that is the body of the function.
- 3. Namespace scope. The scope of an identifier declared in a namespace definition extends from the point of declaration to the end of the namespace body, and its scope includes the scope of any using directive specifying that namespace.
- 4. Global (or global namespace) scope. The scope of an identifier declared outside all namespaces, functions, and classes extends from the point of declaration to the end of the entire file containing the program code.

Note that these are general descriptions of scope categories and not scope rules. The descriptions do not account for name hiding.

- 9.1.1 If a function references a variable that is not declared in its block or its parameter list, is the reference global or local? (pp. 402–403)
- 9.1.2 What is the exception to the scope rule that dictates that a local variable or constant extends from its declaration to the end of the block in which it is declared? (p. 405)
- 9.1.3 What are the four scope categories mentioned in this section? (pp. 409–410)

## 9.2 Lifetime of a Variable

A concept related to, but separate from, the scope of a variable is its lifetime—the period of time during program execution when an identifier actually has memory allocated to it. We have said that storage for local variables is created (allocated) at the moment control enters a function. The variables remain “alive” while the function is executing, and the storage is destroyed (deallocated) when the function exits. In contrast, the lifetime of a global variable is the same as the lifetime of the entire program. Memory is allocated only once, when the program begins executing, and is deallocated only when the entire program terminates. Observe that scope is a compile-time issue, whereas lifetime is a run-time issue.

Lifetime The period of time during program execution when an identifier has memory allocated to it. Automatic variable A variable for which memory is allocated and deallocated when control enters and exits the block in which it is declared. Static variable A variable for which memory remains allocated throughout the execution of the entire program.

In C++, an automatic variable is one whose storage is allocated at block entry and deallocated at block exit. A static variable is one whose storage remains allocated for the duration of the entire program. All global variables are static variables. By default, variables declared within a block are automatic variables. However, you can use the reserved word static when you declare a local variable. If you do so, the variable is a static variable and its lifetime persists from function call to function call.

The next program contains a function that keeps track of the number of times it is called. The output is shown following the program.

```cpp
// This program demonstrates the use of a static variable.
//#include <iostream>
using namespace std;
void Counting();
// Function Counting prints the value of a counter
// each time it is called.

int main()
{
    for (int count = 1; count <= 10; count++)
        counting();
    return 0;
}

/*********************************************************************/

void counting()
{
    static int counter = 0; // counter is defined once, and its
    // value is not reinitialized to 0 on

    counter++; // subsequent calls to counting()
    cout << "count: " << counter << endl;
} // counter is not deallocated here
```

Here is the program's output:

![](img/072322c3be4443731901ac3fb2a79d1a_438_0.png)

It is usually a better idea to declare a local variable as static than to use a global variable. As far as a global variable, the memory for a static variable remains allocated throughout the lifetime of the entire program. But unlike for a global variable, its local scope prevents other functions in the program from tinkering with it.

## Initializations in Declarations

One of the most common things we do in programs is first declare a variable and then, in a separate statement, assign an initial value to the variable. Here's a typical example:

```cpp
int sum;
sum = 0;
```

As we said in Chapter 8, C++ allows you to combine these two statements. The result is known as an initialization in a declaration. Here we initialize sum as part of its declaration:

```cpp
int sum = 0;
```
