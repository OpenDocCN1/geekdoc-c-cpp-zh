
NOTE Partitions are used to structure modules internally and are not visible outside of a module. Thus, users of a module cannot import specific partitions; they must import the entire module. You can use submodules instead of partitions if you want to allow users to selectively import parts of a module.

Earlier it is explained that a module name declaration implicitly includes an import name declaration. This is not the case for partitions.

For example, the datamodel::person partition does not have an implicit import datamodel declaration. In this example, it's even not allowed to add an explicit import datamodel to the datamodel::person interface partition file. Doing so would result in a circular dependency: the datamodel interface file contains an import ::person declaration, while the datamodel::person interface partition file would contain an import datamodel declaration.

To break such circular dependencies, you can move the functionality that the datamodel::person interface partition needs from the datamodel interface file to another partition, which subsequently can be imported by both the datamodel::person interface partition file and the datamodel interface file.

## Implementation Partitions

A partition does not need to be declared in a module interface partition file, it can also be declared in a module implementation partition file, a normal source code file with extension .cpp, in which case it's an implementation partition, sometimes called an internal partition. Such partitions cannot be exported, compared to module interface partitions, which must be exported by the primary module interface file.

For example, suppose you have the following math primary module interface file (math.cppm):

```cpp
export module math; // math module declaration
export namespace Math {
    double superLog(double z, double b);
    double lerpZeta(double lambda, double alpha, double s);
}
```

Suppose further that the implementations of the math functions require some helper functions that must not be exported by the module. An implementation partition is the perfect place to put such helper functions. The following defines such an implementation partition in a file called math_helpers.cpp:

```cpp
module math:details; // math:details implementation partition
double someHelperFunction(double a) { return /* ... */ ; }
```

Other math module implementation files can get access to these helper functions by importing this implementation partition. For example, a math module implementation file (math.cpp) could look like this:

```cpp
module math;
import :details;

double Math::superLog(double z, double b) { return /* ... */; }
double Math::lerpZeta(double lambda, double alpha, double s) { return /* ... */; }
```

With the `import :details;` declaration, the `superLog()` and `lerpZeta()` functions can call `someHelperFunction()`.

Of course, using such implementation partitions with helper functions makes sense only if multiple other source files use those helper functions.

## Private Module Fragment

The primary module interface can include a *private module fragment*. This private module fragment starts with the following line:

```cpp
module :private;
```

Everything after this line is part of the private module fragment. Anything that is defined in this private module fragment is not exported and thus not visible to consumers of the module.

Chapter 9, “Mastering Classes and Objects,” demonstrates the pimpl idiom, also known as the private implementation idiom. It hides all implementation details from consumers of a class. The solution in Chapter 9 requires two files: a primary module interface file and a module implementation file. Using a private module fragment, you can achieve this separation using a single file. Here is a concise example:

```cpp
export module adder;
import std;
export class Adder
{
public:
    Adder();
    virtual ~Adder();
    int add(int a, int b) const;
private:
    class Impl;
    std::unique_ptr<Impl> m_impl;
};

module :private;

class Adder::Impl
{
public:
    ~Impl() { std::println("Destructor of Adder::Impl*"); }
    int add(int a, int b) const { return a + b; }
};

Adder::Adder() : m_impl { std::make_unique<Impl>() } { }
Adder::~Adder() { }
int Adder::add(int a, int b) const { return m_impl->add(a, b); }
```

This class can be tested as follows:

```cpp
Adder adder;
printLn("Value: {}", adder.add(20, 22));
```

Now, to prove that everything in the private module fragment is truly hidden, let's add a public member function getImplementation() at the end of the Adder class:

```cpp
export class Adder
{
    /* ... as before, omitted for brevity ... */
    private:
        class Impl;
        std::unique_ptr<Impl> m_impl;
    public:
        Impl* getImplementation() { return m_impl.get(); }
};
```

The following compiles and works fine:

```cpp
Adder adder;
auto impl { adder.getImplementation() };
```

From the point of view of consumers of the Adder module, getImplementation() returns a pointer to an incomplete type. The code snippet is storing that pointer in a variable called impl. Simply storing a pointer to an incomplete type is fine, as long as you use auto type deduction. However, you cannot do anything with that pointer. Calling add() on that incomplete pointer results in an error:

```cpp
auto result { impl->add(20, 22) }; // Error!
```

The error is something like: use of undefined type 'Adder::Impl'. The reason is that the Adder::Impl class is part of the private module fragment and hence not accessible from consumers of the Adder module.

If you remove the module :private; line from the module interface file, then the previous code snippet compiles and runs fine. You might be surprised at first sight by this; after all, the Adder::Impl class is not explicitly exported. That's correct—it's not explicitly exported, but it is implicitly exported because the Adder class is exported and the Impl class is declared within the Adder class.

## Header Units

When importing a module, you use an import declaration such as the following:

```cpp
import person;
```

If you have legacy code, such as a person.h header file defining a Person class, then you can modularize it by converting it to a proper module, person.cppm, and use import declarations to make it available to client code. However, sometimes you cannot modularize such headers. Maybe your Person class should remain usable by compilers that do not yet have support for modules. Or maybe the person.h header is part of a third-party library that you cannot modify. In such cases, you can import your header file directly, as follows:

```cpp
import "person.h";
```

With such a declaration, everything in the person.h header file becomes implicitly exported. Additionally, macros defined in the header become visible to client code, which is not the case for real modules, neither for your own modules nor for the named std and std.compat modules.

Such an import declaration can include relative or absolute paths to header files, and you can use < > instead of "" to search in the system include directories:

```cpp
import "include/person.h"; // Can include a relative or absolute path.
import <person.h>; // Search in system include directories.
```

Compared to using #include to add a header file, using import will improve build throughput, as the person.h header will implicitly be converted to a module and hence be compiled only once, instead of every time when the header is included in a source file. As such, it can be used as a standardized way to support precompiled header files, instead of using compiler-dependent precompiled header file support.

For each import declaration naming a header file, the compiler creates a module with an exported interface similar to what the header file defines, i.e., it implicitly exports everything from the header file. This is called a header unit. The procedure for this is compiler dependent, so check the documentation of your compiler to learn how to work with header units.

> NOTE By importing a header unit, the preprocessor definitions from that header unit become available to you. However, if you export import a header unit, its preprocessor definitions are not exported further. Any code that needs access to those preprocessor definitions needs to explicitly import the header unit.

## Importable Standard Library Headers

All C++ headers, such as <iostream>, <vector>, <string>, and so on, are importable headers that can be imported with an import declaration. That means you can, for example, write the following:

```cpp
import <vector>;
```

Of course, starting with C++23, it's more convenient to simply import the named module called std, instead of manually importing those importable headers that you need. For example, the following makes everything in the Standard Library available for your use:

```cpp
import std;
```

As you know by now, importable C++ Standard Library headers don't have any .h extension, e.g., <vector>, and they define everything in the std namespace or a subnamespace of std.

In C, the names of Standard Library header files end with .h, such as <stdio.h>, and namespaces are not used.

Most of the Standard Library functionality from C is available in C++ but is provided through two different headers:

- The recommended versions without the .h extension but with a c prefix, for example, <cstdio>. These put everything in the std namespace.
- The C-style versions with the .h extension, for example, <cstdio>. These do not use namespaces. Their use is discouraged, except when you are writing code that needs to be
