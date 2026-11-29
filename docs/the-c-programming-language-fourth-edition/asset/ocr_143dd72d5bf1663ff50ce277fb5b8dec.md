Copying Containers; Moving Containers; Resource Management;
Suppressing Operations

+   •

# Templates

Parameterized Types; Function Templates; Function Objects; Variadic
Templates; Aliases

+   •

# Advice

ptg10564057

# 3.1 Introduction

This chapter aims to give you an idea of C++’s support for abstraction and
resource management without going into a lot of detail. It informally
presents ways of defining and using new types ( user-defined types). In
particular, it presents the basic properties, implementation techniques, and
language facilities used for concrete classes, abstract classes, and class
hierarchies. Templates are introduced as a mechanism for parameterizing
types and algorithms with (other) types and algorithms. Computations on
user-defined and built-in types are represented as functions, sometimes
generalized to template functions and function objects. These are the
language facilities supporting the programming styles known as object-
oriented programming and generic programming. The next two chapters
follow up by presenting examples of standard-library facilities and their
use.

The assumption is that you have programmed before. If not, please consider
reading a textbook, such as Programming: Principles and Practice Using
C++ [Stroustrup,2009], before continuing here. Even if you have
programmed before, the language you used or the applications you wrote
may be very different from the style of C++ presented here. If you find this
“lightning tour”