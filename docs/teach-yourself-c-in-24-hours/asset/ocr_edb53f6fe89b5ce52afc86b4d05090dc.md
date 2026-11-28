# Quiz

+   1. With overloaded functions, how does the compiler know which version to call?
+      A. The function's name
+      B. The function's number and type of parameters
+      C. The function's return type

+   2. Can you use overloaded functions with defaults?
+      A. Yes
+      B. No
+      C. I don't need this kind of pressure; I test poorly.

+   3. When destroying a pointer in a destructor, what should be assigned to the pointer for safety?
+      A. NULL
+      B. 0
+      C. Either a or b

# Answers

+   1. B. The compiler ignores the name and return type. Only the name, number, and parameter type matter.

+   2. A. Absolutely, as long as the number and types of parameters remain unique among versions of the functions (because that's how the compiler figures out which one to call).

+   3. C. Setting it to NULL or 0 has the same effect, making it a null pointer.