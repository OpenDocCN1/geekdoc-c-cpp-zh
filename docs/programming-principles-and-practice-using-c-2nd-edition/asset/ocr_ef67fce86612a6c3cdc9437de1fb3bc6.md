# Review

+   1. What does "Caveat emptor!" mean?
+   2. What is the default meaning of copying for class objects?
+   3. When is the default meaning of copying of class objects appropriate?
+      When is it inappropriate?
+   4. What is a copy constructor?
+   5. What is a copy assignment?
+   6. What is the difference between copy copy assignment and copy initialization?
+   7. What is shallow copy? What is deep copy?
+   8. How does the copy of a vector compare to its source?
+   9. What are the five "essential operations" for a class?
+   10. What is an explicit constructor? Where would you prefer one over the
+       (default) alternative?
+   11. What operations may be invoked implicitly for a class object?
+   12. What is an array?
+   13. How do you copy an array?
+   14. How do you initialize an array?
+   15. When should you prefer a pointer argument over a reference argument?
+       Why?
+   16. What is a C-style string?
+   17. What is a palindrome?

# Terms

+   array
+   array initialization
+   copy assignment
+   copy constructor
+   deep copy
+   default constructor
+   essential operations
+   explicit constructor
+   move assignment
+   move construction
+   palindrome
+   shallow copy

# Exercises

+   1. Write a function, char* strcpy(const char*), that copies a C-style string
+      into memory it allocates on the free store. Do not use any standard li-
+      brary functions. Do not use subscripting; use the dereference operator *
+      instead.
+   2. Write a function, char* findx(const char* s, const char* x), that finds the
+      first occurrence of the C-style string x in s. Do not use any standard li-
+      brary functions. Do not use subscripting; use the dereference operator *
+      instead.
+   3. Write a function, int strcmp(const char* s1, const char* s2), that compares
+      C-style strings. Let it return a negative number if s1 is lexicographically