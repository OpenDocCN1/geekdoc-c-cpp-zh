}
-- end example]

+   7 A non-type template-parameter shall not be declared to have floating-point, class, or void type. [Example:
+   template<double> class X; // error
+   template<double>* pd> class Y; // OK
+   template<double>& rd> class Z; // OK
+   -- end example]

+   8 A non-type template-parameter of type “array of T” or of function type T is adjusted to be of type “pointer to T”. [Example:
+   template<int* a> struct R { /* ... */ };
+   template<int b[5]> struct S { /* ... */ };
+   int p;
+   R<p>; // OK
+   S<p>; // OK due to parameter adjustment
+   int v[5];
+   R<v>; // OK due to implicit argument conversion
+   S<v>; // OK due to both adjustment and conversion
+   -- end example]

+   9 A default template-argument is a template-argument (17.3) specified after = in a template-parameter. A default template-argument may be specified for any kind of template-parameter (type, non-type, template) that is not a template parameter pack (17.5.3). A default template-argument may be specified in a template declaration. A default template-argument shall not be specified in the template-parameter-lists of the definition of a member of a class template that appears outside of the member’s class. A default template-argument shall not be specified in a friend class template declaration. If a friend function template declaration specifies a default template-argument, that declaration shall be a definition and shall be the only declaration of the function template in the translation unit.

+   10 The set of default template-arguments available for use is obtained by merging the default arguments from all prior declarations of the template in the same way as default function arguments are (11.3.6). [Example:
+   template<class T1, class T2 = int> class A;
+   template<class T1 = int, class T2> class A;
+   is equivalent to
+   template<class T1 = int, class T2 = int> class A;
+   -- end example]

+   11 If a template-parameter of a class template, variable template, or alias template has a default template-argument, each subsequent template-parameter shall either have a default template-argument supplied or be a template parameter pack. If a template-parameter of a primary class template, primary variable template, or alias template is a template parameter pack, it shall be the last template-parameter. A template parameter pack of a function template shall not be followed by another template parameter unless that template parameter can be deduced from the parameter-type-list (11.3.5) of the function template or has a default argument (17.8.2). A template parameter of a deduction guide template (17.9) that does not have a default argument shall be deducible from the parameter-type-list of the deduction guide template. [Example:
+   template<class T1 = int, class T2> class B; // error
+   // U can neither be deduced from the parameter-type-list nor specified
+   template<class... T, class... U> void f() { } // error
+   template<class... T, class D> void g() { } // error]