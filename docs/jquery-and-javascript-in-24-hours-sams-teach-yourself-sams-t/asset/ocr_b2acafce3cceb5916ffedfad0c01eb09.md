# include Files

Try as hard as you can to keep from including files in header files. The ideal minimum is the header file for the class from which the current class. Other mandatory includes will be those for objects that are members of the class being declared. Classes that are merely pointed to or referenced only need forward references of the form.

Don't leave out an #include file in a header just because you assume that whatever .cpp file includes this one also will have the needed #include.

# const

Use const wherever appropriate: for parameters, variables, and member functions. Often there is a need for both a const and a non-const version of a function; don't leave one out if both are needed. Be careful when explicitly casting from const to non-const and vice versa—sometimes this is the only way to do something—but be certain that it makes sense, and include a comment.

# Summary

After 24 hours, you're ready to start tackling your own programming projects with the C++ language.

The complexity of the language might still seem daunting—Bjarne Stroustrop created a language so powerful that it remains in vogue over 37 years after its creation.

There's a lot more to be learned about C++, and you could immediately dive into more advanced books, courses, and websites.

Don't do that yet.

The best way to grow your knowledge of C++ is to apply what you've learned to your own code. Many of the features of the language require familiarity to master, such as operator overloading, templates, and object-oriented class hierarchies.

Even a lifetime C++ coder discovers new techniques and capabilities of the language.

# Q&A

Q. Why use try blocks when you can use general exception handling?
A. The try block allows specific exception handling within that section of code. You get to have general handling for all code and specific handling for the code within the try block.