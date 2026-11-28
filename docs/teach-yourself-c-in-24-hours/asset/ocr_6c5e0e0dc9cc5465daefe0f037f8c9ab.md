+   2. In the code template `<class T>`, what is the T?
+   
+   A. The parameterized type
+   
+   B. A member variable
+   
+   C. A class identifier

+   3. In the ParamList program (Listing 23.1), how does the compiler know when to destruct the objects contained within the linked list?
+   
+   A. It occurs automatically.
+   
+   B. The linked lists fall out of scope.
+   
+   C. The linked list must delete them.

# Answers

+   1. B. The compiler knows because the prefix `template <class T>` is used.
+   
+   2. A. The T will appear in the class wherever a specific data type would have appeared in a normal class.
+   
+   3. C. When the main function exits, the linked lists fall out of scope, and the destructor for that class is called. Because the individual (contained) objects are dynamically allocated, it is up to the linked list to delete them also.

# Activities

+   1. Compare the ParamList program in Listing 23.1 to the LinkedList program in Listing 19.1 and note all the differences.
+   
+   2. Extend the ParamList program by adding a Dog class. Store it in a linked list and treat it just like Cat objects in the main() function.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org. cadenhead.org.