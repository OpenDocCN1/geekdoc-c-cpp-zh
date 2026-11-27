interconvertible.

If two objects are pointer-interconvertible, then they have the same address, and it is possible to obtain a pointer to one from a pointer to the other via a **reinterpret_cast** (5.2.10). [_Note_: An array object and its first element are not pointer-interconvertible, even though they have the same address. —_end note_]

5 A pointer to cv-qualified (3.9.3) or cv-unqualified **_void_** can be used to point to objects of unknown type. Such a pointer shall be able to hold any object pointer. An object of type **_cv void_**\* shall have the same representation and alignment requirements as **_cv_** **char\***.

# 3.9.3 CV-qualifiers [basic.type.qualifier]

1 A type mentioned in 3.9.1 and 3.9.2 is a _cv-unqualified type_. Each type which is a cv-unqualified complete or incomplete object type or is **_void_** (3.9) has three corresponding cv-qualified versions of its type: a _cv- qualified version_, a _volatile-qualified version_, and a _const-volatile-qualified version_. The type of an object (1.8) includes the cv-qualifiers specified in the _decl-specifier-seq_ (7.1), _declarator_ (Clause 8), _type-id_ (8.1), or _new-type-id_ (5.3.4) when the object is created.

+   (1.1) — A _const object_ is an object of type **const T** or a non-mutable subobject of such an object.
+   (1.2) — A _volatile object_ is an object of type **volatile T**, a subobject of such an object, or a mutable subobject of a const volatile object.
+   (1.3) — A _const volatile object_ is an object of type **const volatile T**, a non-mutable subobject of such an object, a const subobject of a volatile object, or a non-mutable volatile subobject of a const object.

The cv-qualified or cv-unqualified versions of a type are distinct types; however, they shall have the same representation and alignment requirements (3.11).<sup>55)</sup>

2 A compound type (3.9.2) is not cv-qualified by the cv-qualifiers (if any) of the types from which it is compounded. Any cv-qualifiers applied to an array type affect the array element type, not the array type (8.3.4).

3 See 8.3.5 and 9.2.2.1 regarding function types that have _cv-qualifiers_.

4 There is a partial ordering on cv-qualifiers, so that a type can be said to be _more cv-qualified_ than another. Table 10 shows the relations that constitute this ordering.

Table 10 — Relations on const and volatile

| no cv-qualifier | < | const |
| no cv-qualifier | < | volatile |
| no cv-qualifier | < | const volatile |
| const | < | const volatile |
| volatile | < | const volatile |

5 In this International Standard, the notation _cv_ (or _cv1_, _cv2_, etc.), used in the description of types, represents an arbitrary set of cv-qualifiers, i.e., one of {**const**}, {**volatile**}, {**const**, **volatile**}, or the empty set. For a type _T_, the _top-level cv-qualifiers_ of that type are those denoted by _cv_. [_Example_: The type corresponding to the _type-id_ **const int&&** has no top-level cv-qualifiers. The type corresponding to the _type-id_ **volatile int \* const** has the top-level cv-qualifier **const**. For a class type C, the type corresponding to the _type-id_ **C::\* volatile** (int) **const** has the top-level cv-qualifier **volatile**. —_end example_]

6 CV-qualifiers applied to an array type attach to the underlying element type, so the notation "_cv_ T", where T is an array type, refers to an array whose elements are so-qualified. An array type whose elements are cv-qualified is also considered to have the same cv-qualifications as its elements. [_Example_:

<sup>55)</sup> The same representation and alignment requirements are meant to imply interchangeability as arguments to functions, return values from functions, and non-static data members of unions.