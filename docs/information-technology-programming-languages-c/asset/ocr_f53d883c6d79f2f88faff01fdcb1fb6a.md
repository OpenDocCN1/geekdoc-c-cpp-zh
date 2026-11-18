```
});
process& g();
void f() {
    process::reschedule(); // OK: no object necessary
    g().reschedule(); // g() is called
}
```

— end example]

2 A static member may be referred to directly in the scope of its class or in the scope of a class derived
(Clause 13) from its class; in this case, the static member is referred to as if a qualified-id expression was
used, with the nested-name-specifier of the qualified-id naming the class scope from which the static member
is referred. [Example:

```
int g();
struct X {
    static int g();
};
struct Y : X {
    static int i;
};
int Y::i = g(); // equivalent to Y::g();
```

— end example]

3 If an unqualified-id (8.1) is used in the definition of a static member following the member's declarator-id,
and name lookup (6.4.1) finds that the unqualified-id refers to a static member, enumerator, or nested type
of the member's class (or of a base class of the member's class), the unqualified-id is transformed into a
qualified-id expression in which the nested-name-specifier names the class scope from which the member is
referenced. [Note: See 8.1 for restrictions on the use of non-static data members and non-static member
functions. — end note]

4 Static members obey the usual class member access rules (Clause 14). When used in the declaration of a
class member, the static specifier shall only be used in the member declarations that appear within the
member-specification of the class definition. [Note: It cannot be specified in member declarations that appear
in namespace scope. — end note]

# 12.2.3.1 Static member functions [class.static.mfct]

+   1 [Note: The rules described in 12.2.1 apply to static member functions. — end note]

+   2 [Note: A static member function does not have a this pointer (12.2.2.1). — end note] A static member
+   function shall not be virtual. There shall not be a static and a non-static function with the same name
+   and the same parameter types (16.1). A static member function shall not be declared const, volatile,
+   or const volatile.

# 12.2.3.2 Static data members [class.static.data]

+   1 A static data member is not part of the subobjects of a class. If a static data member is declared thread_
+   local there is one copy of the member per thread. If a static data member is not declared thread_local
+   there is one copy of the data member that is shared by all the objects of the class.

+   2 The declaration of a non-inline static data member in its class definition is not a definition and may be of
+   an incomplete type other than cv void. The definition for a static data member that is not defined inline
+   in the class definition shall appear in a namespace scope enclosing the member's class definition. In the
+   definition at namespace scope, the name of the static data member shall be qualified by its class name using
+   the :: operator. The initializer expression in the definition of a static data member is in the scope of its
+   class (6.3.7). [Example: