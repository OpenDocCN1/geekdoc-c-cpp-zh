Don't use @public! If you do — go directly to jail, do not pass Go, and do not collect $200. If you have to ask why, reread the first part of this chapter, the last part of the previous chapter, and Chapter 3.

Another level also exists: @package: On 64-bit machines, an instance variable acts like @public inside the framework that defines the class, but like @private outside. I mention it because you may see it in some of the Cocoa header files, but it's beyond the scope of this book.

What you have just done implements one of the fundamental concepts in object-oriented programming — encapsulation. Data and functions are now both members of the object. You no longer use sets of global variables or structs that you pass from one function to another as arguments. Instead, you use objects that have their own data and functions as members.

Now that you have the interface done, it's time to write the code that makes this class actually do something.

# The Implementation — Coding the Methods

The @interface directive, which I discuss earlier in this chapter, declares a class's interface. This is where another developer (or even you) can go to understand the class's capabilities and behavior. But it's here in the implementation that the real work is described and done.

Just as with the interface, I break the implementation down into a number of steps and explain what you are doing as you go along. Here are the steps:

+   1. Add the implementation compiler directive.
+   2. Define the createBudget: method.
+   3. Define the rest of the methods.

# Adding the implementation compiler directive

Type the following line of code after the @end statement into main.m and before main: