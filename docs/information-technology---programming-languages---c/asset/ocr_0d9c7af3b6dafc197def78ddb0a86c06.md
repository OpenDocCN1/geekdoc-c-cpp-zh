position within their respective lists, the convention is that the implicit object parameter, if present, is always the first parameter and the implied object argument, if present, is always the first argument.

+   4 For non-static member functions, the type of the implicit object parameter is
+   — “lvalue reference to cv X” for functions declared without a ref-qualifier or with the & ref-qualifier
+   — “rvalue reference to cv X” for functions declared with the && ref-qualifier
+   where X is the class of which the function is a member and cv is the cv-qualification on the member function declaration. [Example: for a const member function of class X, the extra parameter is assumed to have type “reference to const X”. — end example] For conversion functions, the function is considered to be a member of the class of the implied object argument for the purpose of defining the type of the implicit object parameter. For non-conversion functions introduced by a using-declaration into a derived class, the function is considered to be a member of the derived class for the purpose of defining the type of the implicit object parameter. For static member functions, the implicit object parameter is considered to match any object (since if the function is selected, the object is discarded). [Note: No actual type is established for the implicit object parameter of a static member function, and no attempt will be made to determine a conversion sequence for that parameter (13.3.3). — end note]

+   5 During overload resolution, the implicit object argument is indistinguishable from other arguments. The implicit object parameter, however, retains its identity since conversions on the corresponding argument shall obey these additional rules:
+   — no temporary object can be introduced to hold the argument for the implicit object parameter; and
+   — no user-defined conversions can be applied to achieve a type match with it.
+   For non-static member functions declared without a ref-qualifier, an additional rule applies:
+   — even if the implicit object parameter is not const-qualified, an rvalue can be bound to the parameter as long as in all other respects the argument can be converted to the type of the implicit object parameter. [Note: The fact that such an argument is an rvalue does not affect the ranking of implicit conversion sequences (13.3.3.2). — end note]

+   6 Because other than in list-initialization only one user-defined conversion is allowed in an implicit conversion sequence, special rules apply when selecting the best user-defined conversion (13.3.3, 13.3.3.1). [Example:
+   class T {
+   public:
+       T();
+   };
+   class C : T {
+   public:
+       C(int);
+   };
+   T a = 1; // ill-formed: T(C(1)) not tried
+   — end example]

+   7 In each case where a candidate is a function template, candidate function template specializations are generated using template argument deduction (14.8.3, 14.8.2). Those candidates are then handled as candidate functions in the usual way.125) A given name can refer to one or more function templates and also to a set

(125) The process of argument deduction fully determines the parameter types of the function template specializations, i.e., the parameters of function template specializations contain no template parameter types. Therefore the function template specializations can be treated as normal (non-template) functions for the remainder of overload resolution.

# § 13.3.1