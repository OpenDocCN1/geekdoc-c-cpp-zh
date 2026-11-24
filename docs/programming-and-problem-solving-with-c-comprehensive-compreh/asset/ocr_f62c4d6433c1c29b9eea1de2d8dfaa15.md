![](bbox=[0.192, 0.085, 0.805, 0.345])

FIGURE 12.5 Including Header Files

the preprocessor looks for the file in the standard include directory, which contains all the header files supplied by the C++ system. If you enclose the name of the header file in double quotes, #include "months.h" then the preprocessor will look for the file in the programmer's current directory. This mechanism allows us to write our own header files that contain type declarations and constant declarations. We can use a simple #include directive instead of retyping the declarations in every program that needs them (see FIGURE 12.5).

Header files also play an important role in preserving information hiding when we implement a class, as we see next.

# Specification and Implementation Files

An abstract data type consists of two parts: a specification and an implementation. The specification describes the behavior of the data type without reference to its implementation. The implementation creates an abstraction barrier by hiding both the concrete data representation and the code for the operations.

The TimeOfDay class declaration serves as the specification of TimeOfDay. This declaration presents the public interface to the user in the form of function prototypes. To implement the TimeOfDay class, we provided function definitions for all the member functions.

In C++, it is customary (but not required) to package the class declaration