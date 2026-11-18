— for all the non-static data members of X that are of a class type M (or array thereof), each such class type has a copy constructor whose first parameter is of type const M& or const volatile M&;119

Otherwise, the implicitly-declared copy constructor will have the form X::X(X&)

+   9 If the definition of a class X does not explicitly declare a move constructor, one will be implicitly declared as defaulted if and only if
+   - X does not have a user-declared copy constructor,
+   - X does not have a user-declared copy assignment operator,
+   - X does not have a user-declared move assignment operator,
+   - X does not have a user-declared destructor, and
+   - the move constructor would not be implicitly defined as explicitly deleted.

> [Note: When the move constructor is not implicitly declared or explicitly supplied, expressions that otherwise would have invoked the move constructor may instead invoke a copy constructor. — end note]

+   10 The implicitly-declared move constructor for class X will have the form X::X(X&&)

+   11 An implicitly-declared copy/move constructor is an inline public member of its class. A defaulted copy/move constructor for a class X is defined as deleted (8.4.3) if X has:
+   - a variant member with a non-trivial corresponding constructor and X is a union-like class,
+   - a non-static data member of class type M (or array thereof) that cannot be copied/moved because overload resolution (13.3), as applied to M's corresponding constructor, results in an ambiguity or a function that is deleted or inaccessible from the defaulted constructor,
+   - a direct or virtual base class B that cannot be copied/moved because overload resolution (13.3), as applied to B's corresponding constructor, results in an ambiguity or a function that is deleted or inaccessible from the defaulted constructor,
+   - any direct or virtual base class or non-static data member of a type with a destructor that is deleted or inaccessible from the defaulted constructor,
+   - for the copy constructor, a non-static data member of rvalue reference type, or
+   - for the move constructor, a non-static data member or direct or virtual base class with a type that does not have a move constructor and is not trivially copyable.

+   12 A copy/move constructor for class X is trivial if it is not user-provided and if
+   - class X has no virtual functions (10.3) and no virtual base classes (10.1), and
+   - the constructor selected to copy/move each direct base class subobject is trivial, and
+   - for each non-static data member of X that is of class type (or array thereof), the constructor selected to copy/move that member is trivial;

119) This implies that the reference parameter of the implicitly-declared copy constructor cannot bind to a volatile lvalue; see C.1.9.

§ 12.8