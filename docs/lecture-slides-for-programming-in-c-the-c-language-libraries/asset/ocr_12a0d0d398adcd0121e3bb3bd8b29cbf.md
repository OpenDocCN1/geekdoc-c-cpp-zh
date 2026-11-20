# Reference Collapsing Examples

+   Due to reference collapsing, T&& syntax may not always be an rvalue reference. Example:
+   
+   ```cpp
+   using IntRef = int&;
+   int i = 0;
+   IntRef&& r = i; // r is int& (i.e., lvalue reference)
+   ```

+   Example:
+   
+   ```cpp
+   using IntRef = int&;
+   using IntRefRef = int&&;
+   using ConstIntRefRef = const int&&;
+   using ConstIntRef = const int&;
+   using T1 = const IntRef&; // T1 is int&
+   using T2 = const IntRefRef&; // T2 is int&
+   using T3 = IntRefRef&&; // T3 is int&&
+   using T4 = ConstIntRef&&; // T4 is const int&
+   using T5 = ConstIntRefRef&&; // T5 is const int&&
+   ```

+   Example:
+   
+   ```cpp
+   int i = 0;
+   int& j = i;
+   auto&& k = j;
+   // j cannot be inferred to have type int
+   // since rvalue reference cannot be bound to lvalue
+   // j inferred to have type int&
+   // reference collapsing of int& && yields int&
+   ```