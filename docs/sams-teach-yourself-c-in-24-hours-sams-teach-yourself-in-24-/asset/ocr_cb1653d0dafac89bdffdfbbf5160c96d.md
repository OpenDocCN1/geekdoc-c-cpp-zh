+   3. What is the default mechanism for passing variables to a called function in C++? What are some of the techniques to override that mechanism?
+   
+   A. Pass by value
+   B. Pass by reference
+   C. Pass the salad

# Answers

+   1. C. A reference is an alias or synonym for another variable or object.

+   2. B. The ampersand (&) is used when declaring a reference. References must be initialized when declared. You cannot have a null reference like you can with pointers.

+   3. A. Pass by value, where a copy of the variable is passed to the function, not the original—which prevents the function from changing the original value. Pointers are one way to get around pass by value since the address of the original value is passed. References are another since the alias for the original variable is passed.

# Activities

+   1. Modify the ReturnPointer program to use references rather than pointers.

+   2. Rewrite the ReferenceSwap program to swap three numbers.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.