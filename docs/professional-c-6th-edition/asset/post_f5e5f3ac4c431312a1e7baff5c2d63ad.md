
double calculatePriceInDollars()
{
    if (hasEliteSuperRewardsStatus()) { return 0; }
    return getNumberOfMiles() * 0.1;
}

std::string getPassengerName() { return m_passengerName; }
void setPassengerName(std::string name) { m_passengerName = name; }

int getNumberOfMiles() { return m_numberOfMiles; }
void setNumberOfMiles(int miles) { m_numberOfMiles = miles; }

bool hasEliteSuperRewardsStatus() { return m_hasEliteSuperRewardsStatus; }
void setHasEliteSuperRewardsStatus(bool status)
{
    m_hasEliteSuperRewardsStatus = status;
}

private:
    std::string m_passengerName { "Unknown Passenger" };
    int m_numberOfMiles { 0 };
    bool m_hasEliteSuperRewardsStatus { false };
};

## Using Classes

To use the AirlineTicket class, you first need to import its module:

```
import airline_ticket;
```

The following sample program makes use of the class. This example shows the creation of a stack-based AirlineTicket object:

```
AirlineTicket myTicket;
myTicket.setPassengerName("Sherman T. Socketwrench");
myTicket.setNumberOfMiles(700);
double cost { myTicket.calculatePriceInDollars() };
println("This ticket will cost ${}", cost);
```

The AirlineTicket example exposes you to the general syntax for creating and using classes. Of course, there is much more to learn, and that's the topic of Chapters 8, 9, and 10.

## Scope Resolution

As a C++ programmer, you need to familiarize yourself with the concept of a scope, which defines where an item is visible. Every name in your program, including variable, function, and class names, is in a certain scope. You create scopes with namespaces, function definitions, blocks delimited by curly braces, and class definitions. Variables that are initialized in the initialization statement for loops and range-based for loops are scoped to that for loop and are not visible outside the for loop. Similarly, variables initialized in an initializer for if or switch statements are scoped to that if or switch statement and are not visible outside that statement. When you try to access a variable, function, or class, the name is first looked up in the nearest enclosing scope, then the parent scope, and so forth, up to the global scope. Any name not in a namespace, function, block delimited by curly braces, or class is assumed to be in the global scope. If it is not found in the global scope, at that point the compiler generates an undefined symbol error.

Sometimes names in scopes hide identical names in other scopes. Other times, the scope you want is not part of the default scope resolution from that particular line in the program. If you don't want the default scope resolution for a name, you can qualify the name with a specific scope using the scope resolution operator :: . The following example demonstrates this. The example defines a class Demo with a get() member function, a get() function that is globally scoped, and a get() function that is in the NS namespace.

```
class Demo
{
    public:
        int get() { return 5; }
};

int get() { return 10; }

namespace NS
{
    int get() { return 20; }
}
```

The global scope is unnamed, but you can access it specifically by using the scope resolution operator by itself (with no name prefix). The different get() functions can be called as follows. In this example, the code itself is in the main() function, which is always in the global scope:

```
int main()
{
    Demo d;
    println("{}", d.get());        // prints 5
    println("{}", NS::get());      // prints 20
    println("{}", ::get());        // prints 10
    println("{}", get());          // prints 10
}
```

If the earlier namespace called NS is defined as an unnamed / anonymous namespace, that is, a namespace without a name as follows:

```
namespace
{
    int get() { return 20; }
}
```

then the following line will cause a compilation error about ambiguous name resolution because you would have a get() defined in the global scope, and another get() defined in the unnamed namespace.

```
println("{}", get());
```

The same error occurs if you add the following using directive right before the main() function:

```
using namespace NS;
```

## Uniform Initialization

Before C++11, initialization of types was not always uniform. For example, take the following definitions of a circle, once as a structure, and once as a class:

```
struct CircleStruct
{
    int x, y;
    double radius;
};
```

```
class CircleClass
{
    public:
        CircleClass(int x, int y, double radius)
            : m_x { x }, m_y { y }, m_radius { radius } {}
    private:
        int m_x, m_y;
        double m_radius;
};
```

In Pre-C++11, initialization of a variable of type `CircleStruct` and a variable of type `CircleClass` looked different:

```
CircleStruct myCircle1 = { 10, 10, 2.5 };
CircleClass myCircle2(10, 10, 2.5);
```

For the structure version, you can use the `{ ... }` syntax. However, for the class version, you needed to call the constructor using function notation: `( ... )`.

Since C++11, you can more uniformly use the `{ ... }` syntax to initialize types, as follows:

```
CircleStruct myCircle3 = { 10, 10, 2.5 };
CircleClass myCircle4 = { 10, 10, 2.5 };
```

The definition of `myCircle4` automatically calls the constructor of `CircleClass`. Even the use of the equal sign is optional, so the following are identical:

```
CircleStruct myCircle5 { 10, 10, 2.5 };
CircleClass myCircle6 { 10, 10, 2.5 };
```

As another example, in the section “Structs” earlier in this chapter, an `Employee` structure is initialized as follows:

```
Employee anEmployee;
anEmployee.firstInitial = 'J';
anEmployee.lastInitial = 'D';
anEmployee.employeeNumber = 42;
anEmployee.salary = 80'000;
```

With uniform initialization, this can be rewritten as follows:

```
Employee anEmployee { 'J', 'D', 42, 80'000 };
```

Uniform initialization is not limited to structures and classes. You can use it to initialize almost anything in C++. For example, the following code initializes all four variables with the value 3:

```
int a = 3;
int b(3);
int c { 3 }; // Uniform initialization
int d { 3 }; // Uniform initialization
```

Uniform initialization can be used to perform zero-initialization of variables; you just specify an empty set of curly braces, as shown here:

```
int e {}; // Uniform initialization, e will be 0
```

This syntax can also be used with structures. If you create an instance of the Employee struct as follows, then its data members are default initialized, which, for primitive types such as char and int, means they’ll contain whatever random data is left in memory:

Employee anEmployee;

However, if you create the instance as follows, then all data members are zero initialized:

```
Employee anEmployee {};
```

A benefit of using uniform initialization is that it prevents narrowing. When using the old-style assignment syntax to initialize variables, C++ implicitly performs narrowing, as shown here:

```
int main()
{
    int x = 3.14;
}
```

For the statement in main(), C++ automatically truncates 3.14 to 3 before assigning it to x. Some compilers might issue a warning about this narrowing, while others won’t. In any case, narrowing conversions should not go unnoticed, as they might cause subtle or not so subtle bugs. With uniform initialization, the assignment to x must generate a compilation error if your compiler fully conforms to the C++11 standard:

```
int x { 3.14 }; // Error because narrowing
```

If a narrowing cast is what you need, I recommend using the gsl::narrow_cast() function available in the Guidelines Support Library (GSL).

Uniform initialization can also be used in the constructor initializer to initialize arrays that are members of a class.

```
class MyClass
{
    public:
        MyClass()
        : m_array { 0, 1, 2, 3 }
        {
        }
    private:
        int m_array[4];
};
```

Uniform initialization can be used with the Standard Library containers as well—such as std::vector, already demonstrated earlier in this chapter.

> NOTE Considering all these benefits, it is recommended to use uniform initialization over using the assignment syntax to initialize variables. Hence, this book uses uniform initialization wherever possible.
