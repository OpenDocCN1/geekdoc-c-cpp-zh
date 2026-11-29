# Chapter 23

# STL

The Standard Template Library (STL) provides a set of tools beyond those that are provided by the “base” C++ language. While a comprehensive discussion of the features of the STL is far beyond the scope of this text, there are several libraries that offer extremely important features with which you should become comfortable. Note: rather than assuming that

```
using namespace std;
```

is at the top of every code example, each data type, function, or variable derived from the STL will be shown with the prefix std::. Highlights which parts of the examples below come from the STL, and which part of the language.

# 23.1 #include <utility>
#include <tuple> (C++11)

The pair class, found in <utility>, links two values which may be of different types. The tuple class, introduced in C++11, links any number of values which may be of different types. For example, to link a student’s identification number (an integer) and their grade point average (a Float), we can write:

```
std::pair<int, float> grades = { 11233, 3.81 };
```