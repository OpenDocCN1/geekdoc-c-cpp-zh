+   Even though the use of the virtual keyword is optional when overriding, use it anyway; it helps to remind you that it is virtual, and also keeps the declaration consistent.

# Class Definitions

Try to keep the definitions of member functions in the same order as the declarations. It makes things easier to find.

When defining a function, place the return type and all other modifiers on a previous line so that the class name and function name begin on the left margin. This makes it much easier to find functions.

# include Files

Try as hard as you can to keep from including files into header files. The ideal minimum is the header file for the class that the current class derives from. Other mandatory includes will be those for objects that are members of the class being declared. Classes that are merely pointed to or referenced only need forward references of the form.

Don't leave out an #include file in a header just because you assume that whatever .cpp file includes this one will also have the needed #include.

# const

Use const wherever appropriate: for parameters, variables, and member functions. Often there is a need for both a const and a non-const version of a function; don't leave one out if both are needed. Be careful when explicitly casting from const to non-const and vice versa—sometimes this is the only way to do something—but be certain that it makes sense, and include a comment.

# Summary

After 24 hours, you're ready to start tackling your own programming projects with the C++ language.

The complexity of the language might still seem daunting—Bjarne Stroustrup created a language so powerful that it remains in vogue three decades after its creation.

There's a lot more to learned about C++, and you could immediately dive into more advanced books, courses, and websites.