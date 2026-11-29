# Chapter 22

*Run-Time Type Information* describes the techniques for explicitly navigating class hierarchies. In particular, the type conversion operations dynamic_cast and static_cast are presented, as is the operation for determining the type of an object given one of its base classes (typedef).

# 16.2 Class Basics

Here is a very brief summary of classes:

+   - A class is a user-defined type.

+   - A class consists of a set of members. The most common kinds of members are data members and member functions.

+   - Member functions can define the meaning of initialization (creation), copy, move, and cleanup (destruction).

+   - Members are accessed using . (dot) for objects and -> (arrow) for pointers.