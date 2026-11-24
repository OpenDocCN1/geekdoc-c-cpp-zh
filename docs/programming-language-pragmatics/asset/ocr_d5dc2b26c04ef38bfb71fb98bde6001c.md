EXAMPLE 10.9
Hiding members of a base class

In C++, public members of a base class are always visible inside the methods of a derived class. They are visible to users of the derived class only if the base class name is preceded with the keyword public in the first line of the derived class’s declaration. Of course, we may not always want these members to be visible. In our queue example, we have chosen to pass integers to and from enqueue and dequeue, and to allocate and deallocate the list_nodes internally. If we want to keep these list nodes hidden, we must prevent the user from accessing the head and append methods of class list. We can do so by making List a private base class instead:

```
class queue : private list { ...
```

To make the empty method visible again, we can call it out explicitly:

```
public:
    using list::empty;
```

We will discuss the visibility of class members in more detail in Section 10.2.2.

When an object of a derived class is created in C++, the compiler arranges to call the constructor for the base class first, and then to call the constructor of the derived class. In our queue example, where the derived class lacks a constructor, the list constructor will still be called—which is, of course, what we want. We will discuss constructors further in Section 10.3.

By deriving new classes from old ones, the programmer can create arbitrarily deep class hierarchies, with additional functionality at every level of the tree. The standard libraries for Smalltalk and Java are as many as seven and eight levels deep, respectively. (Unlike C++, both Smalltalk and Java have a single root superclass, Object, from which all other classes are derived. C#, Objective-C, and Eiffel have a similar class; Eiffel calls it ANY.)

EXAMPLE 10.10
Redefining a method in a derived class

# Modifying Base Class Methods

In addition to defining new fields and methods, and hiding those it no longer wants to be visible, a derived class can redefine a member of a base class simply by providing a new version. In our queue example, we might want to define a new head method that “peeks” at the first element of the queue, without removing it:

```
class queue : private list {
...
int head() {
    if (empty())
        throw new list_err("attempt to peek at head of empty queue");
    return list::head()->val;
}
```

Note that the head method of class list is still visible to methods of class queue (but not to its users!) when identified with the scope resolution operator (list::).