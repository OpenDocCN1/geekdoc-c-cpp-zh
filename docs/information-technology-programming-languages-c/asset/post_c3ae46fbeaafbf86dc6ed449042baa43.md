
struct S {
    using T = void();
    T * p = 0;      // OK: brace-or-equal-initializer
    virtual T f = 0; // OK: pure-specifier
};
[—end example]

8 A brace-or-equal-initializer shall appear only in the declaration of a data member. (For static data members, see 12.2.3.2; for non-static data members, see 15.6.2 and 11.6.1.) A brace-or-equal-initializer for a non-static data member specifies a default member initializer for the member, and shall not directly or indirectly cause the implicit definition of a default default constructor for the enclosing class or the exception specification of that constructor.

9 A member shall not be declared with the extern storage-class-specifier. Within a class definition, a member shall not be declared with the thread_local storage-class-specifier unless also declared static.

10 The decl-specifier-seq may be omitted in constructor, destructor, and conversion function declarations only; when declaring another kind of member the decl-specifier-seq shall contain a type-specifier that is not a cv-qualifier. The member-declarator-list can be omitted only after a class-specifier or an enum-specifier or in a friend declaration (14.3). A pure-specifier shall be used only in the declaration of a virtual function (13.3) that is not a friend declaration.

11 The optional attribute-specifier-seq in a member-declaration appertains to each of the entities declared by the member-declarators; it shall not appear if the optional member-declarator-list is omitted.

12 A virt-specifier-seq shall contain at most one of each of virt-specifier. A virt-specifier-seq shall appear only in the declaration of a virtual member function (13.3).

13 Non-static data members shall not have incomplete types. In particular, a class C shall not contain a non-static member of class C, but it can contain a pointer or reference to an object of class C.

14 [ Note: See 8.1 for restrictions on the use of non-static data members and non-static member functions. —end note ]

15 [ Note: The type of a non-static member function is an ordinary function type, and the type of a non-static data member is an ordinary object type. There are no special member function types or data member types. —end note ]

16 [ Example: A simple example of a class definition is

```
struct tnode {
    char tword[20];
    int count;
    tnode *left;
    tnode *right;
};
```

which contains an array of twenty characters, an integer, and two pointers to objects of the same type. Once this definition has been given, the declaration

```
tnode s, *sp;
```

declares s to be a tnode and sp to be a pointer to a tnode. With these declarations, sp->count refers to the count member of the object to which sp points; s.left refers to the left subtree pointer of the object s; and s.right->tword[0] refers to the initial character of the tword member of the right subtree of s.
[—end example]

17 Non-static data members of a (non-union) class with the same access control (Clause 14) are allocated so that later members have higher addresses within a class object. The order of allocation of non-static data members with different access control is unspecified (Clause 14). Implementation alignment requirements might cause two adjacent members not to be allocated immediately after each other; so might requirements for space for managing virtual functions (13.3) and virtual base classes (13.1).

18 If T is the name of a class, then each of the following shall have a name different from T:
- (18.1) — every static data member of class T;
- (18.2) — every member function of class T [Note: This restriction does not apply to constructors, which do not have names (15.1) — end note];
- (18.3) — every class of class T that is itself a type;
- (18.4) — every member template of class T;
- (18.5) — every enumerator of every member of class T that is an unscoped enumerated type; and
- (18.6) — every member of every anonymous union that is a member of class T.

19 In addition, if class T has a user-declared constructor (15.1), every non-static data member of class T shall have a name different from T.

20 The common initial sequence of two standard-layout struct (Clause 12) types is the longest sequence of non-static data members and bit-fields in declaration order, starting with the first such entity in each of the structs, such that corresponding entities have layout-compatible types and either neither entity is a bit-field or both are bit-fields with the same width. [Example:
```
struct A { int a; char b; };
struct B { const int b1; volatile char b2; };
struct C { int c; unsigned : 0; char b; };
struct D { int d; char b : 4; };
struct E { unsigned int e: char b; };
```
The common initial sequence of A and B comprises all members of either class. The common initial sequence of A and C and of A and D comprises the first member in each case. The common initial sequence of A and E is empty. — end example]

21 Two standard-layout struct (Clause 12) types are layout-compatible classes if their common initial sequence comprises all members and bit-fields of both types (6.9).

22 Two standard-layout unions are layout-compatible if they have the same number of non-static data members and corresponding non-static data members (in any order) have layout-compatible types (6.9).

23 In a standard-layout union with an active member (12.3) of struct type T1, it is permitted to read a non-static data member m of another union member of struct type T2 provided m is part of the common initial sequence of T1 and T2; the behavior is as if the corresponding member of T1 were nominated. [Example:
```
struct T1 { int a; b; };
struct T2 { int c; double d; };
union U { T1 t1; T2 t2; };
int f()
{
  U u = { { 1, 2 } }; // active member is t1
  return u.t2.c;      // Ok, as if u.t1.a were nominated
}
— end example] [Note: Reading a volatile object through a non-volatile glvalue has undefined behavior (10.1.7.1).] — end note]

24 If a standard-layout class object has any non-static data members, its address is the same as the address of its first non-static data member. Otherwise, its address is the same as the address of its first base class subobject (if any). [Note: There might therefore be unnamed padding within a standard-layout struct object, but not at its beginning, as necessary to achieve appropriate alignment. — end note] [Note: The object and its first subobject are pointer-interconvertible (6.9.2, 8.2.9). — end note]

## 12.2.1 Member functions

A member function may be defined (11.4) in its class definition, in which case it is an *inline* member function (10.1.6), or it may be defined outside of its class definition if it has already been declared but not defined in its class definition. A member function definition that appears outside the class definition shall appear in a namespace scope enclosing the class definition. Except for member function definitions that appear outside of a class definition, and except for explicit specializations of member function templates of class templates and member function templates (17.7) appearing outside of the class definition, a member function shall not be redeclared.

An inline member function (whether static or non-static) may also be defined outside of its class definition provided either its declaration in the class definition or its definition outside the class definition declares the function as *inline* or *constexpr*. [Note: Member functions of a class in namespace scope have the linkage of that class. Member functions of a local class (12.4) have no linkage. See 6.5. — *end note*]

[Note: There can be at most one definition of a non-inline member function in a program. There may be more than one *inline* member function definition in a program. See 6.2 and 10.1.6. — *end note*]

If the definition of a member function is lexically outside its class definition, the member function name shall be qualified by its class name using the :: operator. [Note: A name used in a member function definition (that is, in the *parameter-declaration-clause* including the default arguments (11.3.6) or in the member function body) is looked up as described in 6.4. — *end note*] [Example:

```
struct X {
typedef int T;
static T count;
void f(T);
};
void X::f(T t = count) { }
```

The member function f of class X is defined in global scope; the notation X::f specifies that the function f is a member of class X and in the scope of class X. In the function definition, the parameter type T refers to the typedef member class T declared in class X and the default argument count refers to the static data member count declared in class X. — *end example*]

[Note: A static local variable or local type in a member function always refers to the same entity, whether or not the member function is *inline*. — *end note*]

Previously declared member functions may be mentioned in *friend* declarations.

Member functions of a local class shall be defined inline in their class definition, if they are defined at all.

[Note: A member function can be declared (but not defined) using a typedef declarator for a function type. The resulting member function has exactly the same type as it would have if the function declarator were provided explicitly, see 11.3.5. For example,

```
typedef void fv();
typedef void fvc() const;
struct S {
fv memfunc1(); // equivalent to: void memfunc1();
void memfunc2();
fvc memfunc3(); // equivalent to: void memfunc3() const;
};
fv S::* pfv1 = &S::memfunc1;
fv S::* pmfv2 = &S::memfunc2;
fvc S::* pmfv3 = &S::memfunc3;
```

Also see 17.3. — *end note*]
