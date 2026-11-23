The only new feature of the interface beyond what you have seen in the class definitions from Chapter 6 is the prototype for the destructor, which looks like this:

```
~CharStack();
```

The destructor for the CharStack class is never invoked explicitly. The definition appears in the interface to let the compiler know that the CharStack class defines a destructor that needs to be called whenever a CharStack object goes out of scope. Clients no longer need to pay attention to how the CharStack class uses the heap, because that class manages its own memory. When the CharStack variables go out of scope, the destructor takes care of freeing any memory allocated on the heap.

# Choosing a representation for the stack elements

As with most of the classes defined in this text, the private section of class does not actually appear in the charstack.h interface. That information is instead hidden away in the file charstackpriv.h. The contents of that file depend entirely on how you choose to represent the data values in the stack.

The first question you should ask yourself is what information needs to be stored inside a stack. A character stack must clearly keep track of the characters that have been pushed in the order in which they appear. As with any collection class, there is no reason to put an arbitrary limit on the number of characters the stack can contain. As the implementer, you therefore need to choose a data structure that can expand dynamically as the program runs.

As you think about what such a structure might look like, one idea you will probably consider is to use a Vector<char> to hold the elements of the stack. Vectors grow dynamically, which is just what you need for this application. In fact, using Vector<char> as the underlying representation makes the implementation extremely easy, as shown in Figures 12-2 and 12-3.

```
**FIGURE 12-2 Private section for CharStack using Vector**

```
/*
 * File: charstackpriv.h
 * -----------------------
 * This file contains the private data for the CharStack class.  In this
 * implementation, the elements are stored in a Vector.
 */
private:
/* Instance variables */
Vector<char> elements;
```
```