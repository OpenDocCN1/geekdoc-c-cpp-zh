[Example:
typedef void *p;
typedef const int *q;
typedef int **pi;
typedef const int **pci;
The composite pointer type of p and q is "pointer to const void"; the composite pointer type of pi and pci is "pointer to const pointer to const int". — end example]

# 8.1 Primary expressions

+   primary-expression
+       literal
+       this
+       ( expression )
+       id-expression
+       lambda-expression
+       fold-expression

# 8.1.1 Literals

1 A literal is a primary expression. Its type depends on its form (5.13). A string literal is an lvalue; all other literals are prvalues.

# 8.1.2 This

1 The keyword this names a pointer to the object for which a non-static member function (12.2.2.1) is invoked or a non-static data member's initializer (12.2) is evaluated.

2 If a declaration declares a member function or member function template of a class X, the expression this is a prvalue of type "pointer to cv-qualifier-seq X" between the optional cv-qualifier-seq and the end of the function-definition, member-declarator, or declarator. It shall not appear before the optional cv-qualifier-seq and it shall not appear within the declaration of a static member function (although its type and value category are defined within a static member function as they are within a non-static member function). [Note: This is because declaration matching does not occur until the complete declarator is known. — end note] Unless the object expression in other contexts, *this is not required to be of complete type for the purposes of class member access (8.2.5) outside the member function body. [Note: Only class members declared prior to the declaration are visible. — end note] [Example:
struct A {
    char g();
    template<class T> auto f(T t) -> decltype(t + g())
    { return t + g(); }
};
template auto A::f(int t) -> decltype(t + g());
— end example]

3 Otherwise, if a member-declarator declares a non-static data member (12.2) of a class X, the expression this is a prvalue of type "pointer to X" within the optional default member initializer (12.2). It shall not appear elsewhere in the member-declarator.

4 The expression this shall not appear in any other context. [Example:
class Outer {
    int a[sizeof(*this)];        // error: not inside a member function
    unsigned int sz = sizeof(*this); // OK: in default member initializer
}
void f() {