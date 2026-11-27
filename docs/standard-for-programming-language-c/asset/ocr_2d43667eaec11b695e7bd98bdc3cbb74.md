+   (1.4) — member function of a class template
+   (1.5) — static data member of a class template
+   (1.6) — static member class of a class template
+   (1.7) — member enumeration of a class template
+   (1.8) — member class template of a class or class template
+   (1.9) — member function template of a class or class template

can be declared by a declaration introduced by `template<>`; that is:
`explicit-specialization:
template <> declaration`

```
[Example:
template<class T> class stream;
template<> class stream<char> { /* ... */ };
template<class T> class Array { /* ... */ };
template<> void sort(Array<char>*v) { /* ... */ }
template<> void sort<char>(Array<char>*&);
]
```

Given these declarations, `stream<char>` will be used as the definition of streams of chars; other streams will be handled by class template specializations instantiated from the class template. Similarly, `sort<char>>` will be used as the sort function for arguments of type `Array<char>*`; other `Array` types will be sorted by functions generated from the template. — end example]

+   2 An explicit specialization shall be declared in a namespace enclosing the specialized template. An explicit specialization whose `declarator-id` or `class-head-name` is not qualified shall be declared in the nearest enclosing namespace of the template, or, if the namespace is inline (7.3.1), any namespace from its enclosing namespace set. Such a declaration may also be a definition. If the declaration is not a definition, the specialization may be defined later (7.3.1.2).

+   3 A declaration of a function template, class template, or variable template being explicitly specialized shall precede the declaration of the explicit specialization. [Note: A declaration, but not a definition of the template is required. — end note] The definition of a class or class template shall precede the declaration of an explicit specialization for a member template of the class or class template. [Example:
+   `template<> class X<int> { /* ... */ }; // error: X not a template
+   template<> class X {
+   `template<> class X<char>> { /* ... */ }; // OK: X is a template
+   — end example]

+   4 A member function, a member function template, a member class, a member enumeration, a member class template, a static data member, or a static data member template of a class template may be explicitly specialized for a specialization that is implicitly instantiated; in this case, the definition of the class template shall precede the explicit specialization for the member of the class template. If such an explicit specialization for the member of a class template names an implicitly-declared special member function (Clause 12), the program is ill-formed.

+   5 A member of an explicitly specialized class is not implicitly instantiated from the member declaration of the class template; instead, the member of the class template specialization shall itself be explicitly defined if its definition is required. In this case, the definition of the class template explicit specialization shall be in scope