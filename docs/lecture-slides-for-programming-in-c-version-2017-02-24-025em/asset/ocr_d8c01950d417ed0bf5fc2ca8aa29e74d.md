+   • **Auto specifier:**
+     `int i = 0;`
+     `auto&& j = i; // reference to reference`

+   • **Class templates:**
+     `template <class T>`
+     `struct Thing {`
+     `    void func(T&&) {} // reference to reference`
+     `    // if T is reference type`
+     `};`
+     `Thing<int&> x;`

+   • If, during type analysis, a reference to a reference type is obtained, the reference to reference is converted to a simple reference via a process called **reference collapsing**.