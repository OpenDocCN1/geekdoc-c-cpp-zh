-- end example]

+   6 Implicit conversions (Clause 7) will be performed on a function argument to convert it to the type of the corresponding function parameter if the parameter type contains no template-parameters that participate in template argument deduction. [Note: Template parameters do not participate in template argument deduction if they are explicitly specified. For example,
+   ```
+   template<class T> void f(T);
+   class Complex {
+   Complex(double);
+   };
+   void g() {
+   f<Complex>(1); // OK, means f<Complex>(Complex(1))
+   }
+   -- end note]
+   ```

+   7 [Note: Because the explicit template argument list follows the function template name, and because conversion member function templates and constructor member function templates are called without using a function name, there is no way to provide an explicit template argument list for these function templates. — end note]

+   8 [Note: For simple function names, argument dependent lookup (6.4.2) applies even when the function name is not visible within the scope of the call. This is because the call still has the syntactic form of a function call (6.4.1). But when a function template with explicit template arguments is used, the call does not have the correct syntactic form unless there is a function template with that name visible at the point of the call. If no such name is visible, the call is not syntactically well-formed and argument-dependent lookup does not apply. If some such name is visible, argument dependent lookup applies and additional function templates may be found in other namespaces. [Example:
+   ```
+   namespace A {
+   struct B { };
+   template<class X> void f(B);
+   }
+   namespace C {
+   template<class T> void f(T);
+   }
+   void g(A::B b) {
+   f<>(b); // ill-formed: not a function call
+   A::f<>(b); // well-formed
+   C::f<>(b); // ill-formed; argument dependent lookup applies only to unqualified names
+   using C::f;
+   f<>(b); // well-formed because C::f is visible; then A::f is found by argument dependent lookup
+   }
+   — end example] — end note]
+   ```

+   9 Template argument deduction can extend the sequence of template arguments corresponding to a template parameter pack, even when the sequence contains explicitly specified template arguments. [Example:
+   ```
+   template<class ... Types> void f(Types ... values);
+   void g() {
+   f<int*, float*>(0, 0, 0); // Types is deduced to the sequence int*, float*, int
+   }
+   — end example]
+   ```