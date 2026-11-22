When revising a source file, the C preprocessor replaces each #include line with the contents of the header file it references.

In Chapters 3 and 6, when we first met user-defined functions, we emphasized the importance of the block comment placed at the beginning of the function and the importance of the function prototype and the comments on its parameters. When taken together, this prototype and its associated commentary provide the basic information needed by a programmer desiring to call the function: What the function does, what type of value it returns (if any), and what types of arguments it operates on. Notice that this is precisely the information placed in the header file.

An important aspect of dividing any problem into manageable chunks is defining the points at which the chunks of the solution come together to form the complete solution. The common boundary between two separate parts of a solution is called the interface. The header file’s purpose is to define the interface between a library and any program that uses the library.

# Cautionary Notes for Header File Design

You will notice that in our header file example, the constant macro defined (PLANET_STRSIZ) has a long name that begins with the library name. This naming strategy reduces the likelihood that the name associated with a constant in the header file will conflict with other constant macro names in the program.

In Section 12.3, we will see how to create an implementation file for a personal library. The header (interface) file and the implementation file are the two essential source files in a personal library.

# EXERCISES FOR SECTION 12.2

# Self-Check

+   1. How can the C preprocessor determine whether a header file name in an #include statement is the name of a system library or of a personal library?
+   2. A function’s __________ and associated __________ are the collection of information that a programmer must know about the function in order to be able to use it.
+   3. A header (interface) file describes __________ the functions of a library do, not __________ they do it.

# Programming

+   1. Look at the table of math library functions in Chapter 3 (Table 3.1). Define a header file myops.h that contains a full description of the interfaces of functions fabs, sqrt, and pow. Then add to this file information about the