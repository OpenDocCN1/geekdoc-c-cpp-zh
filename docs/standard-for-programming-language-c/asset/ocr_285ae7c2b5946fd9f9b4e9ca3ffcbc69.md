4 Complete objects and member subobjects of class type shall have nonzero size.107 [Note: Class objects can be assigned, passed as arguments to functions, and returned by functions (except objects classes for which copying or moving has been restricted; see 12.8). Other plausible operators, such as equality comparison, can be defined by the user; see 13.5. — end note]

5 A union is a class defined with the class-key union; it holds at most one data member at a time (9.3). [Note: Aggregates of class type are described in 8.6.1. — end note]

+   6 A trivially copyable class is a class:
+   (6.1) — where each copy constructor, move constructor, copy assignment operator, and move assignment operator (12.8, 13.5.3) is either deleted or trivial,
+   (6.2) — that has at least one non-deleted copy constructor, move constructor, copy assignment operator, or move assignment operator, and
+   (6.3) — that has a trivial, non-deleted destructor (12.4).

A trivial class is a class that is trivially copyable and has one or more default constructors (12.1), all of which are either trivial or deleted and at least one of which is not deleted. [Note: In particular, a trivially copyable or trivial class does not have virtual functions or virtual base classes. — end note]

+   7 A class S is a standard-layout class if it:
+   (7.1) — has no non-static data members of type non-standard-layout class (or array of such types) or reference,
+   (7.2) — has no virtual functions (10.3) and no virtual base classes (10.1),
+   (7.3) — has the same access control (Clause 11) for all non-static data members,
+   (7.4) — has no non-standard-layout base classes,
+   (7.5) — has at most one base class subobject of any given type,
+   (7.6) — has all non-static data members and bit-fields in the class and its base classes first declared in the same class, and
+   (7.7) — has no element of the set M(S) of types (defined below) as a base class.108

M(X) is defined as follows:

+   (7.8) — If X is a non-union class type with no (possibly inherited (Clause 10)) non-static data members, the set M(X) is empty.
+   (7.9) — If X is a non-union class type whose first non-static data member has type X0 (where said member may be an anonymous union), the set M(X) consists of X0 and the elements of M(X0).
+   (7.10) — If X is a union type, the set M(X) is the union of all M(Ui) and the set containing all Ui, where each Ui is the type of the ith non-static data member of X.
+   (7.11) — If X is an array type with element type Xe, the set M(X) consists of Xe and the elements of M(Xe).
+   (7.12) — If X is a non-class, non-array type, the set M(X) is empty.

[Note: M(X) is the set of the types of all non-base-class subobjects that are guaranteed in a standard-layout class to be at a zero offset in X. — end note]

[Example:

```
struct B { int i; };        // standard-layout class
struct C : B { };           // standard-layout class
struct D : C { };           // standard-layout class
struct E : D { char : 4; }; // not a standard-layout class
```

107) Base class subobjects are not so constrained.
108) This ensures that two subobjects that have the same class type and that belong to the same most derived object are not allocated at the same address (3.10).