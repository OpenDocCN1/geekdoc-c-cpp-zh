
You could define a variable value in a namespace and use it in an example:

```
// Ex2_10.cpp
// Declaring a namespace
#include <iostream>
namespace myStuff
{
    int value {};
}
int main()
{
    std::cout << "Enter an integer: ";
    std::cin >> myStuff::value;
    std::cout << "\nYou entered " << myStuff::value
              << std::endl;
    return 0;
}
```

The myStuff namespace defines a scope, and every name defined within that scope is qualified by the namespace name. To refer to a name declared within a namespace from outside, you must qualify it with the namespace name. Inside the namespace scope, any of the names within it can be referred to without qualification — they are all part of the same family. You must qualify the name value with myStuff, the name of the namespace. If not, the program will not compile. main() refers to names in two different namespaces and in general you can have as many namespaces in your program as you need. You could remove the need to qualify value by adding a using directive:

```
// Ex2_11.cpp
// Using a using directive
#include <iostream>
namespace myStuff
{
    int value {};
}
using namespace myStuff; // Make all the names in myStuff available
int main()
{
    std::cout << "Enter an integer: ";
    std::cin >> value;
    std::cout << "\nYou entered " << value
              << std::endl;
    return 0;
}
```

You could also have a using directive for std. Generally if you use namespaces, you should not add using directives for them throughout your code; otherwise, you might as well not bother with namespaces in the first place. I'll add a using directive for std in some of the examples to keep the code less cluttered and easier to read. When you are starting out with a new programming language, you can do without clutter, no matter how useful it is in practice.

## Multiple Namespaces

A real-world program is likely to involve multiple namespaces. You can have multiple declarations of a namespace with a given name, and the contents of all namespace blocks with the same name are within the same namespace. For example, you might have a program file with two namespaces:

```
namespace sortStuff
{
// Everything in here is within sortStuff namespace
}

namespace calculateStuff
{
// Everything in here is within calculateStuff namespace
// To refer to names from sortStuff they must be qualified
}

namespace sortStuff
{
// This is a continuation of the namespace sortStuff
// so from here you can refer to names in the first sortStuff namespace
// without qualifying them
}
```

A second declaration of a namespace with a given name is a continuation of the first, so you can reference names in the first namespace block from the second without qualifying them. They are all in the same namespace. Of course, you would not organize a source file in this way deliberately, but it can arise quite naturally with header files. For example, you might have something like this:

```
#include <iostream>   // Contents are in namespace std
#include "myheader.h" // Contents are in namespace myStuff
#include <string>     // Contents are in namespace std
// and so on...
```

Here, iostream and string are standard library headers, and myheader.h represents a header file that contains our program code. You have a situation with the namespaces that is an exact parallel of the previous illustration.

This has given you a basic idea of how namespaces work. There is a lot more to namespaces than I have discussed here, but if you grasp this bit, you should be able to find out more about it when you need to without difficulty.

## SUMMARY

This chapter covered the basics of computation. You have learned about all the fundamental types of data provided for in the language, and all the operators that manipulate these types directly.

Although I have discussed all the fundamental types, don't be misled into thinking that's all there is. There are more complex types based on the basic set, as you'll see, and eventually you will be creating original types of your own.

## EXERCISES

- 1. Write a program that asks the user to enter a number and then prints it out, using an integer as a local variable.

- 2. Write a program that reads an integer value from the keyboard into a variable of type int, and uses one of the bitwise operators (i.e., not the % operator) to determine the positive remainder when divided by 8. For example, 29 = (3 x 8) + 5 and -14 = (-2 x 8) + 2 have positive remainder 5 and 2, respectively, when divided by 8.

- 3. Fully parenthesize the following expressions, in order to show the precedence and associativity:
  - 1 + 2 + 3 + 4
  - 16 * 4 / 2 * 3
  - a > b? a : c > d? e: f
  - a & b && c & d

- 4. Create a program that will calculate the aspect ratio of your computer screen, given the width and height in pixels, using the following statements:

```
int width {1280};
int height {1024};
double aspect {width / height};
```

When you output the result, what answer will you get? Is it satisfactory — and if not, how could you modify the code, without adding more variables?

- 5. (Advanced) Without running it, can you work out what value the following code is going to output, and why?

```
unsigned s {555};
int i {static_cast<int>((s >> 4) & ~(-0 << 3))};
cout << i;
```

## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| The main() function | A C++ program consists of one or more functions and must include a global function called `main()`, which is where execution starts. |
| The function body | The executable part of a function is made up of statements contained between braces. |
| Statements | A statement is terminated by a semicolon and can be spread over several lines. |
| Names | Named objects, such as variables or functions, can have names that consist of a sequence of letters, underscores, and digits, the first of which is a letter or an underscore. Uppercase and lowercase letters are distinguished. |
| Reserved words | Reserved words in C++ are called keywords. You must not use keywords as names for things in your code. |
| Fundamental types | All constants and variables in C++ are of a given type. The fundamental types are `char`, `signed char`, `unsigned char`, `wchar_t`, `short`, `unsigned short`, `int`, `unsigned int`, `long`, `unsigned long`, `long long`, `unsigned long long`, `bool`, `float`, `double`, and `long double`. |
| Declarations | You define the name and type of a variable in a definition statement that ends with a semicolon. You can also specify initial values for variables in a definition. |
| The const modifier | You can protect the value of a variable by using the `const` modifier. This prevents direct modification of the variable within the program. Any attempt to modify a `const` variable will result in a compiler error message. |
| Automatic variables | By default, a variable is automatic, which means that it exists only from the point at which it is declared to the end of the scope in which it is defined, indicated by the first closing brace after its definition. |
| static variables | A variable may be declared as `static`, in which case, it continues to exist for the life of the program. It can be accessed only within the scope in which it was defined. |
| Global variables | Variables can be declared outside of all blocks within a program, in which case, they have global namespace scope. Variables with global namespace scope are accessible throughout a program, except where a local variable exists with the same name as the global variable. Even then, they can still be reached by using the scope resolution operator. |
| Enumerations | An enumeration is a type that you define with a fixed set of values. You should use type-safe enumerations that you define using the keywords `enum class`. |
| Namespaces | A namespace defines a scope where each of the names declared within it is qualified by the namespace name. Referring to names from outside a namespace requires the names to be qualified. You can access individual objects in a namespace from outside the namespace by using the namespace name to qualify the object name. Alternatively, you can supply a `using` declaration for each name from the namespace that you want to reference. |
