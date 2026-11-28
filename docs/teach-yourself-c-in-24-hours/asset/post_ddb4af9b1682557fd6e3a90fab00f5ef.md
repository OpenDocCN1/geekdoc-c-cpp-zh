
In the body of the program, an Animal pointer is used to point to the various derived objects in turn. The virtual member functions are invoked, and, based on the run-time binding of the pointer, the correct function is called in the derived class.

It would cause a compile-time error to try to instantiate an Animal or a Mammal, because both are abstract data types.

## Which Types Are Abstract?

In one program, the class Animal is abstract; in another it is not. What determines whether to make a class abstract?

The answer to this question is decided not by any real-world, intrinsic factor, but by what makes sense in your program. If you are writing a program that depicts a farm or a zoo, you might want Animal to be an abstract data type but Dog to be a class from which you can instantiate objects.

On the other hand, if you are making an animated kennel, you might want to keep Dog as an abstract data type and only instantiate types of dogs: retrievers, terriers, and so forth. The level of abstraction is a function of how finely you need to distinguish your types.

## Summary

During this hour, you learned about abstract data types and pure virtual functions, two aspects of the C++ language that make its support for object-oriented programming more robust.

An abstract data type is a class that cannot be implemented as an object. Instead, it defines common member variables and functions for its derived classes.

A function becomes a pure virtual function by adding = 0 to the end of its declaration. If a class contains at least one pure function, the class is an abstract data type.

The compiler will not allow objects of an abstract data type to be instantiated.

## Q&A

Q. What does percolating functionality upward mean?
A. This refers to the idea of moving shared functionality upwards into a common base class. If more than one class shares a function, it is desirable to find a common base class in which that function can be stored.

Q. Is percolating upward always a good thing?
A. Yes, if you are percolating shared functionality upward; no, if all you are moving is an interface. If all the derived classes can't use the member function, it is a mistake to move it up into a common base class. If you do, you must check the runtime type of the object before deciding whether you can invoke the function.

Q. Why is dynamic casting bad?
A. The point of virtual functions is to let the virtual table, rather than the programmer, determine the runtime type of the object.

Q. Why bother making an abstract data type? Why not just make it nonabstract and avoid creating any objects of that type?
A. The purpose of many of the conventions in C++ is to enlist the compiler in finding bugs to avoid runtime bugs in completed code. Making a class abstract by giving it pure virtual functions causes the compiler to flag any objects created of that abstract type as errors. It also means that you can share the abstract data types with other applications or programmers.

Q. Has anyone ever studied Silbo, the whistling language used on Gomera in the Canary Islands?
A. The best reference on the topic of Silbo Gomero and similar forms of speech is Whistled Languages, a 1976 book by R. G. Busnel and A. Classe that's available at many public libraries.

Silbo allows shepherds to communicate over deep ravines and narrow valleys at distances of 3 miles or more. The language has fallen into disuse on the island of 21,000.

The disappearance of rural society and the introduction of the telephone reduced the Gomeran whistle to being used primarily in demonstrations (although these days schoolchildren are being taught it).

A speaker of Silbo Gomero is referred to in Spanish as a silbador.

## Workshop

You've just learned more about polymorphism and should answer a few questions and do a couple of exercises to firm up your knowledge.

### Quiz

- 1. Is there a difference between a virtual member function and an overridden member function in the base class?
  - A. Yes
  - B. No
  - C. Reply hazy, try again

- 2. What makes an abstract data type abstract?
  - A. The abstract keyword
  - B. It has at least one pure virtual function.
  - C. It has all pure virtual functions.

- 3. Is it okay to supply base class member functions that apply only to specific derived classes?
  - A. Yes
  - B. No
  - C. It varies.

### Answers

- 1. A. A virtual function expects to be overridden in the derived classes. An overridden function does not be in derived classes.
- 2. B. The class is abstract because it has at least one pure virtual function that cannot be called directly. Because of that function, you cannot create a concrete example of that class and must derive a class from the abstract with the proper methods and instantiate from the derived class.
- 3. B. Base class member functions that apply only to some classes make it much harder to use derived objects. The function only can be called after checking the data type of each object.

## Activities

- 1. Modify the Animal program in Listing 18.5 to instantiate an object of Animal or Mammal type. What does the compiler tell you and why?

- 2. Modify the Mammal13 program in Listing 18.2 to see what happens if you remove the if test in lines 55—58 and call the purr( ) member function in all cases. Which objects work properly and which fail?

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

This page intentionally left blank

## HOUR 19

## Storing Information in Linked Lists

### What You'll Learn in This Hour:

- What a linked list is
- How to create a linked list
- How to encapsulate functionality through inheritance

## Linked Lists and Other Structures

Arrays are much like Tupperware products. They are great containers, but they are each a fixed size. If you pick a container that is too large, you waste space in your storage area. If you pick one that is too small, there’s not enough room to hold what you need to store.

One way to solve this problem is with a linked list. A linked list is a data structure that consists of small containers that connect together. Containers, in this context, are classes that contain the objects to be held in the list. The idea is to write a class that holds one object of your data—such as one Cat or one Rectangle—and knows how to point to the next container in the list. You create one container for each object and chain them together.

These linked containers are called nodes. The first node in the list is called the head, and the last node in the list is called the tail.

Lists come in three fundamental forms. From simplest to most complex, they are

- Singly linked
- Doubly linked
- Trees

In a singly linked list, each node points to the next one forward, but not backward. To find a particular node, you start at the top and go from node to node in sequence. A doubly linked list enables you to move backward and forward to the next node and previous node. A tree is a complex structure built from nodes, each of which can point in two or three directions. Figure 19.1 shows these three fundamental structures.

FIGURE 19.1 Linked lists.

![](img/edf6bc96416225d5333d1b5ac6bd8347_302_0.png)

Computer scientists have created even more complex and clever data structures, most of which rely on interconnecting nodes.

## Linked List Case Study

In this section, we examine a linked list in detail as a case study into how to use inheritance, polymorphism, and encapsulation to manage large projects. It's also a chance to explore how to create complex structures in C++.

## Delegation of Responsibility

A fundamental premise of object-oriented programming is that each object does one thing very well and delegates to other objects anything that is not part of its mission.

An automobile is an example of this idea. The engine's job is to produce the power. Distribution of that power is not the engine's job; that is up to the transmission. Turning is not the job of the engine or the transmission; that is delegated to the wheels.

A well-designed machine has lots of small, well-understood parts, each doing its own job and working together to accomplish a greater good. A well-designed program is much the same: Each class sticks to its own assignment, but together they create a functioning program.

## Component Parts

The linked list will consist of nodes. The node class itself will be abstract; we'll use three subtypes to accomplish the work. There will be a head and tail node to manage those parts of the list and zero or more internal nodes. The internal nodes will keep track of the actual data to be held in the list.

Note that the data and the list are quite distinct. You can save any type of data you like in a list. It isn't the data that is linked together; it is the node that holds the data that is linked.

The program doesn't actually know about the nodes; it only works with the list. The list does little work, simply delegating to the nodes.

The LinkedList program in Listing 19.1 is covered in detail. The source code is heavily commented to better explain how each part works.

## LISTING 19.1 The Full Text of LinkedList.cpp

```
1: // Demonstrates an object-oriented approach to
2: // linked lists. The list delegates to the node.
3: // The node is an abstract data type. Three types of
4: // nodes are used, head nodes, tail nodes and internal
5: // nodes. Only the internal nodes hold data.
6: //
7: // The Data class is created to serve as an object to
8: // hold in the linked list.
9: //
10: #include <iostream>
11:
12: enum { kIsSmaller, kIsLarger, kIsSame };
13:
14: // Data class to put into the linked list
15: // Any class in this linked list must support two
16: // functions: show (displays the value) and compare
```
