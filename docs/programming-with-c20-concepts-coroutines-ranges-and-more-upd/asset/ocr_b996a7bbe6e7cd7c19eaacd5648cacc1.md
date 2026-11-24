# Chapter 3
Ranges:
The next-generation STL

In this chapter, we will see the first and largest user of Concepts (see Chapter 1 on page 17): ranges. Ranges are a new element of the STL that makes using algorithms more concise and adds the ability to write code in a functional style.

# 3.1 Motivation

Probably one of the most powerful parts of C++ is the STL. Although the STL is not used fully in some embedded projects, the library is frequently used, saving us users a lot of time reinventing the wheel. Ranges improve the STL in various ways, as we will see in this section.

# 3.1.1 Avoid code duplication

The first motivation for using ranges is probably the most obvious one. The <algorithm> header gives us nice tools such as equal to check whether two containers are equivalent. Here is an example for two strings:

```
const std::string firstText{"Hello"};
const std::string secondText{"Bello"};
```