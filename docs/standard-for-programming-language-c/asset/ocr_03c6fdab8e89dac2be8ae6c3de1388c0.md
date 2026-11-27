```
int b[sizeof(*this)];   // OK
struct Inner {
    int c[sizeof(*this)];   // error: not inside a member function of Inner
};
};
— end example]
```

# 5.1.3 Parentheses

A parenthesized expression (E) is a primary expression whose type, value, and value category are identical to those of E. The parenthesized expression can be used in exactly the same contexts as those where E can be used, and with the same meaning, except as otherwise indicated.

# 5.1.4 Names

+   id-expression:
+     qualified-id
+     unqualified-id

+   1 An id-expression is a restricted form of a primary-expression. [Note: An id-expression can appear after . and -> operators (5.2.5). — end note]
+   2 An id-expression that denotes a non-static data member or non-static member function of a class can only be used:
+      (2.1) — as part of a class member access (5.2.5) in which the object expression refers to the member's class(65) or a class derived from that class, or
+      (2.2) — to form a pointer to member (5.3.1), or
+      (2.3) — if that id-expression denotes a non-static data member and it appears in an unevaluated operand. [ Example:
+      struct S {
+          int m;
+      };
+      int i = sizeof(S::m);   // OK
+      int j = sizeof(S::m + 42);   // OK
+      — end example]

# 5.1.4.1 Unqualified names

+   unqualified-id:
+     identifier
+     operator-function-id
+     conversion-function-id
+     literal-operator-id
+     ~ class-name
+     ~ decltype-specifier
+     template-id

+   1 An identifier is an id-expression provided it has been suitably declared (Clause 7). [Note: For operator-function-ids, see 13.5; for conversion-function-ids, see 12.3.2; for literal-operator-ids, see 13.5.8; for template-ids, see 14.2. A class-name or decltype-specifier prefixed by ~ denotes a destructor; see 12.4. Within the definition of a non-static member function, an identifier that names a non-static member is transformed to a

(65) This also applies when the object expression is an implicit (*this) (9.2.2).