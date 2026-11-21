# # Free Functions and Macros

Other sections in this book have focused on C++’s powerful support for generic programming and object-oriented programming. Still and all, there’s something to be said for plain old functions, and even for the macro facilities inherited (so to speak) from the C language.

Have you ever used a language that supported nested functions? If so, you might have wondered whether it’s possible, or worthwhile, to try to get the same effect in C++, and you can find the answer in Item 33. What are preprocessor macros good for, even though much of the time they can be downright evil? Turn to Items 34 and 35 for these answers and more.

But first, there’s a certain kind of “machine-like” programming structure that’s incredibly useful in many application domains and crops up frequently in real-world systems. From a language point of view, this structure can often make it desirable to write functions that return pointers to—themselves! What is this programming structure, and how can we write such odd-looking recursive function declarations? For the answer, turn to Item 32.

# ITEM 32: RECURSIVE DECLARATIONS DIFFICULTY: 6

> Can you write a function that returns a pointer to itself? If so, why would you want to?

+   1. What is a pointer to function? How can it be used?
+   2. Assume it is possible to write a function that can return a pointer to itself. That function could equally well return a pointer to any function with the same signature as itself. When might this be useful? Explain.
+   3. Is it possible to write a function F() that returns a pointer to itself? It should be usable in the following natural way: