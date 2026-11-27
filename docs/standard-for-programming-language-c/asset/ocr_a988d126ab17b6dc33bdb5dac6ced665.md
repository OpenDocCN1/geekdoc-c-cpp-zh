18 If T is the name of a class, then each of the following shall have a name different from T:

+   (18.1) — every static data member of class T;
+   (18.2) — every member function of class T [ Note: This restriction does not apply to constructors, which do not have names (12.1) — end note ];
+   (18.3) — every member of class T that is itself a type;
+   (18.4) — every member template of class T;
+   (18.5) — every enumerator of every member of class T that is an unscoped enumerated type; and
+   (18.6) — every member of every anonymous union that is a member of class T.

19 In addition, if class T has a user-declared constructor (12.1), every non-static data member of class T shall have a name different from T.

20 The common initial sequence of two standard-layout struct (Clause 9) types is the longest sequence of non-static data members and bit-fields in declaration order, starting with the first such entity in each of the structs, such that corresponding entities have layout-compatible types and either neither entity is a bit-field or both are bit-fields with the same width. [ Example:

```
struct A { int a; char b; };
struct B { const int b1; volatile char b2; };
struct C { int c; unsigned : 0; char b; };
struct D { int d; char b : 4; };
struct E { unsigned int e; char b; };
```

The common initial sequence of A and B comprises all members of either class. The common initial sequence of A and C and of A and D comprises the first member in each case. The common initial sequence of A and E is empty. — end example ]

21 Two standard-layout struct (Clause 9) types are layout-compatible classes if their common initial sequence comprises all members and bit-fields of both classes (3.9).

22 Two standard-layout unions are layout-compatible if they have the same number of non-static data members and corresponding non-static data members (in any order) have layout-compatible types (3.9).

23 In a standard-layout union with an active member (9.3) of struct type T1, it is permitted to read a non-static data member m of another union member of struct type T2 provided m is part of the common initial sequence of T1 and T2; the behavior is as if the corresponding member of T1 were nominated. [ Example:

```
struct T1 { int a, b; };
struct T2 { int c; double d; };
union U { T1 t1; T2 t2; };
int f()
{
    U u = { .t2 = 1, 2 }; // active member is t1
    return u.t2.c; // OK, as if u.t1.a were nominated
}
```

— end example ] [ Note: Reading a volatile object through a non-volatile glvalue has undefined behavior (7.1.7.1). — end note ]

24 If a standard-layout class object has any non-static data members, its address is the same as the address of its first non-static data member. Otherwise, its address is the same as the address of its first base class subobject (if any). [ Note: There might therefore be unnamed padding within a standard-layout struct object, but not at its beginning, as necessary to achieve appropriate alignment. — end note ] [ Note: The object and its first subobject are pointer-interconvertible (3.9.2, 5.2.9). — end note ]