
```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<int, std::string> mymap = { {1, "First"}, {2, "Second"},
        {3, "Third"}, {4, "Fourth"} };
    int findbykey = 2;
    auto foundit = mymap.find(findbykey);

    if (foundit != mymap.end())
    {
        std::cout << "Key found." << '\n';
        std::cout << "Deleting the element..." << '\n';
        mymap.erase(foundit);
    }
    else
    {
        std::cout << "Key not found." << '\n';
    }

    for (const auto& el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

## 39.12 Lambda Expressions

Write a program that defines a vector of integers. Sort the vector in a descending order using the `std::sort` function, and a user-provided lambda function as a predicate.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 5, 10, 4, 1, 3, 15 };
    std::sort(std::begin(v), std::end(v), [](int x, int y) { return x > y; });
    for (const auto& el : v)
    {
        std::cout << el << '\n';
    }
}
```

## CHAPTER 39 EXERCISES

Write a program that defines a vector of integers. Use the `std::count_if` function and a user-provided lambda function to count only even numbers.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 5, 10, 4, 1, 3, 8 };
    int mycount = std::count_if(std::begin(v), std::end(v), [](int x)
    {return x % 2 == 0; });
    std::cout << "The number of even numbers is: " << mycount;
}
```

Write a program that defines a local lambda expression that can capture and modify the variable defined inside the main() function:

```cpp
#include <iostream>

int main()
{
    int x = 123;
    std::cout << "The value of a local variable is: " << x << '\n';
    auto mylambda = [&x](){ x++; };
    mylambda();
    std::cout << "Lambda captured and changed the local variable to: "
    << x << '\n';
}
```

## CHAPTER 40

## C++ Standards

C++ is an ISO standardized programming language. There are different C++ standards:

- C++98
- C++03
- C++11
- C++14
- C++17
- C++20

Everything starting with C++11 is referred to as “Modern C++.” These standards define the language in great technical detail. They also serve as manuals for C++ compiler writers. It is a mind-boggling set of rules and specifications. The C++ standards can be bought, or a draft version can be downloaded for free. These drafts closely resemble the final C++ standard. When C++ code can be successfully transferred and compiled on different platforms (machines or compilers), and when C++ implementation closely follows the standard, we say that the code is portable. This is often referred to as portable C++.

The standards surrounded by braces represent the so-called “Modern C++.” Each standard describes the language and introduces new language and library features. It may also introduce changes to the existing rules. We will describe notable features in each of these standards.

## 40.1 C++11

C++11 is an ISO C++ standard, published in 2011. To compile for this standard, add the `-std=c++11` flag to a command-line compilation string if compiling with g++ or clang. If using Visual Studio, choose Project / Options / Configuration Properties / C/C++ / Language / C++ Language Standard and choose C++11. New Visual Studio versions already support this standard out of the box. We have already described the notable C++11 features in previous chapters, and here we will briefly go through them once again and introduce a few new ones:

### 40.1.1 Automatic Type Deduction

This standard introduces the auto keyword which deduces the type of the variable based on the variable's initializer:

```cpp
int main()
{
    auto mychar = 'A';
    auto myint = 123 + 456;
    auto mydouble = 456.789;
}
```

### 40.1.2 Range-based Loops

The range-based loops allow us to iterate over the range, such as C++ standard-library containers:

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 10, 20, 40, 5, -20, 75 };
    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

The range-based for loop is of the following form: for ( type element : container ). This is read as for each element in a container (do something).

### 40.1.3 Initializer Lists

Initializer lists, represented by braces { } allow us to initialize objects in a uniform way.

We can initialize single objects:

```cpp
int main()
{
    int x{ 123 };
    int y = { 456 };
    double d{ 3.14 };
}
```

And containers:

```cpp
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
}
```

List initialization also prevents narrowing conversions. If we tried to initialize our integer object with a double value inside the initializer list, the compilation would fail:

```cpp
int main()
{
    int x = { 123.45 }; // Error, does not allow narrowing
}
```

When initializing our objects, we should prefer initializer lists {} to old-style parentheses ().

### 40.1.4 Move Semantics

C++ 11 standard introduces the move semantics for classes. We can initialize our objects by moving the data from other objects. This is achieved through move constructors and move assignment operators. Both accept the so-called rvalue reference as an argument. Lvalue is an expression that can be used on the left-hand side of the assignment operation. rvalues are expressions that can be used on the right-hand side of an assignment. The rvalue reference has the signature of some_type&&. To cast an expression to an rvalue reference, we use the std::move function. A simple move constructor and move assignment signature are:

```cpp
class MyClass
{
public:
    MyClass(MyClass&& otherobject) // move constructor
    {
        //implement the move logic here
    }

    MyClass& operator=(MyClass&& otherobject) // move assignment operator
    {
        // implement the copy logic here
        return *this;
    }
};
```

### 40.1.5 Lambda Expressions

Lambda expressions are anonymous function objects. They allow us to write a short code snippet to be used as a standard-library function predicate. Lambdas have a capture list, marked by [] where we can capture local variables by reference or copy, parameter list with optional parameters marked with (), and a lambda body, marked with {}. An empty lambda looks like [] () {};. A simple example of counting only the even numbers in a set using the lambda as a predicate:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto counteven = std::count_if(std::begin(v), std::end(v),
        [](int x) {return x % 2 == 0; }); // lambda expression
    std::cout << "The number of even vector elements is: " << counteven;
}
```

### 40.1.6 The constexpr Specifier

The constexpr specifier promises the variable or a function can be evaluated during compile-time. If the expression can not be evaluated during compile-time, the compiler emits an error:

```cpp
int main()
{
    constexpr int n = 123;        //OK, 123 is a compile-time constant
                                  // expression
    constexpr double d = 456.78;  //OK, 456.78 is a compile-time constant
                                  // expression
    constexpr double d2 = d;      //OK, d is a constant expression
    int x = 123;
    constexpr int n2 = x;         //compile-time error
    // the value of x is not known during
    // compile-time
}
```

### 40.1.7 Scoped Enumerators

The C++11 standard introduces the scoped enumerators. Unlike the old enumerators, the scoped enumerators do not leak their names into the surrounding scope. Scoped enums have the following signature: `enum class Enumerator_Name [value1, value2 etc]` signature. A simple example of a scoped enum is:

```cpp
enum class MyEnum
{
    myFirstvalue,
    mysecondvalue,
    mythirdvalue
};
int main()
{
    MyEnum myenum = MyEnum::myfirstvalue;
}
```

### 40.1.8 Smart Pointers

Smart pointers point to objects, and when the pointer goes out of scope, the object gets destroyed. This makes them smart in the sense that we do not have to worry about manual deallocation of allocated memory. The smart pointers do all the heavy lifting for us.

There are two kinds of smart pointers, the unique pointer with an `std::unique_ptr<type>` signature and a shared pointer with an `std::shared_ptr<type>` signature. The difference between the two is that we can have only one unique pointer pointing at the object. In contrast, we can have multiple shared pointers pointing at an object. When the unique pointer goes out of scope, the object gets destroyed, and the memory is
