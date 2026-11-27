# 14.6 Name resolution [temp.res]

Three kinds of names can be used within a template definition:

+   (1.1) — The name of the template itself, and names declared within the template itself.
+   (1.2) — Names dependent on a template-parameter (14.6.2).
+   (1.3) — Names from scopes which are visible within the template definition.

A name used in a template declaration or definition and that is dependent on a template-parameter is assumed not to name a type unless the applicable name lookup finds a type name or the name is qualified by the keyword typename. [Example:

```
// no B declared here
class X;
template<class T> class Y {
    class Z; // forward declaration of member class
    void f() {
        X* a1; // declare pointer to X
        T* a2; // declare pointer to T
        Y* a3; // declare pointer to Y<T>
        Z* a4; // declare pointer to Z
        typedef typename T::A TA; // declare pointer to T's A
        TA* a5; // declare pointer to T's A
        typename T::A* a6; // T::A is not a type name:
        T::A* a7; // multiplication of T::A by a7; ill-formed, no visible declaration of a7
        B* a8; // B is not a type name:
    } // multiplication of B by a8; ill-formed, no visible declarations of B and a8
};
// end example]
```

When a qualified-id is intended to refer to a type that is not a member of the current instantiation (14.6.2.1) and its nested-name-specifier refers to a dependent type, it shall be prefixed by the keyword typename, forming a typename-specifier. If the qualified-id in a typename-specifier does not denote a type or a class template, the program is ill-formed.

```
typename-specifier:
    typename nested-name-specifier identifier
    typename nested-name-specifier template_opt simple-template-id
```

If a specialization of a template is instantiated for a set of template-arguments such that the qualified-id prefixed by typename does not denote a type or a class template, the specialization is ill-formed. The usual qualified name lookup (3.4.3) is used to find the qualified-id even in the presence of typename. [Example:

```
struct A {
    struct X {};
    int X;
};
struct B {
    struct X {};
};
template<class T> void f(T t) {
    typename T::X x;
}
```