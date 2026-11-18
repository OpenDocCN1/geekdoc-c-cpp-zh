# 14 Member access control [class.access]

A member of a class can be

+   (1.1) — private; that is, its name can be used only by members and friends of the class in which it is declared.
+   (1.2) — protected; that is, its name can be used only by members and friends of the class in which it is declared, by classes derived from that class, and by their friends (see 14.4).
+   (1.3) — public; that is, its name can be used anywhere without access restriction.

A member of a class can also access all the names to which the class has access. A local class of a member function may access the same names that the member function itself may access.113)

Members of a class defined with the keyword class are private by default. Members of a class defined with the keywords struct or union are public by default. [Example:

```
class X {
    int a;        // X::a is private
};

struct S {
    int a;        // S::a is public
};
— end example ]
```

Access control is applied uniformly to all names, whether the names are referred to from declarations or expressions. [Note: Access control applies to names nominated by friend declarations (14.3) and using-declarations (10.3.3). — end note] In the case of overloaded function names, access control is applied to the function selected by overload resolution. [Note: Because access control applies to names, if access control is applied to a typedef name, only the accessibility of the typedef name itself is considered. The accessibility of the entity referred to by the typedef name is not considered. For example,

```
class A {
class B { };
public:
typedef B BB;
};

void f() {
A::BB x;        // OK, typedef name A::BB is public
A::B y;         // access error; A::B is private
}
— end note ]
```

It should be noted that it is access to members and base classes that is controlled, not their visibility. Names of members are still visible, and implicit conversions to base classes are still considered, when those members and base classes are inaccessible. The interpretation of a given construct is established without regard to access control. If the interpretation established makes use of inaccessible member names or base classes, the construct is ill-formed.

All access controls in Clause 14 affect the ability to access a class member name from the declaration of a particular entity, including parts of the declaration preceding the name of the entity being declared and, if

113) Access permissions are thus transitive and cumulative to nested and local classes.