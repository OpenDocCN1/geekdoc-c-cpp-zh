# Chapter 23 Standard Template Library

# 23.1 Introduction

One of the real strengths of C++ language is its support for template. A template allows the programmer to create classes and functions that are required for generic programming. A standard template library(STL) is another feature of C++ for generic programming developed by Alexander Stepanov and Meng Lee of Hewlett Packard. It is basically a collection of generic classes and functions for storing and processing data. Almost every thing in STL is a template. Most of the popular C++ compilers support STL as a part of C++ class library. Due to the availability of large number of in-built functions and operators in STL, programmer develop efficient programs easily with minimum number of lines of source code. STL consists of C++ template classes to provide common programming data structures such as lists, vectors, string storage and manipulation. An important characteristic of STL is its portability that means it is not limited to a particular operating system. This book will not make an attempt to cover the entire STL, instead here, we will give an overview of STL and discuss the usage of STL with example of common algorithms and containers.

# 23.2 Components of Standard Template Library

STL is a collection of several components. The three basic components of STL are:

+   1. Containers
+   2. Algorithms
+   3. Iterators

STL components are available as a part of C++ standard library and are defined in the namespace std. To use STL components, we must include the directive using namespace std. These components work in associated manner and can be used for different programming problems. The next section discuss these components and their applicability for programming different problems.