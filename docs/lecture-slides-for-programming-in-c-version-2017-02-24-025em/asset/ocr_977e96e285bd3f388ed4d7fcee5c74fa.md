+   - For our third attempt, we propose the following code for the (template) function wrapper:
+     ```cpp
+     template <class T>
+     void wrapper(const T& p) {
+         func(p);
+     }
+     ```

+   - If, for example, the function argument is a non-const object, calls to wrapper and func (with the same argument) will have different behaviors.

+   - Suppose, for example, that we have the following declaration:
+     ```cpp
+     void func(int&);
+     int i;
+     ```

+   - Then, the following two function calls are not equivalent:
+     ```cpp
+     wrapper(i);
+     // ERROR: wrapper cannot call func, as this
+     // would discard const qualifier
+   
+     func(i);
+     // OK
+     ```

+   - Problem: The original and forwarded arguments do not match in terms of cv-qualifiers.