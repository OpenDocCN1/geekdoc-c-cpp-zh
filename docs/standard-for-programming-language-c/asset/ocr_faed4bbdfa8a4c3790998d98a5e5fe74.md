# # Annex A (informative) Grammar summary [gram]

This summary of C++ grammar is intended to be an aid to comprehension. It is not an exact statement of the language. In particular, the grammar described here accepts a superset of valid C++ constructs. Disambiguation rules (6.8, 7.1, 10.2) must be applied to distinguish expressions from declarations. Further, access control, ambiguity, and type rules must be used to weed out syntactically valid but meaningless constructs.

# ## A.1 Keywords [gram.key]

New context-dependent keywords are introduced into a program by `typedef` (7.1.3), `namespace` (7.3.1), class (Clause 9), enumeration (7.2), and `template` (Clause 14) declarations.

+   typedef-name:
+     identifier
+   namespace-name:
+     identifier
+     namespace-alias
+   namespace-alias:
+     identifier
+   class-name:
+     identifier
+     simple-template-id
+   enum-name:
+     identifier
+   template-name:
+     identifier

Note that a `typedef-name` naming a class is also a `class-name` (9.1).

# ## A.2 Lexical conventions [gram.lex]

+   hex-quad:
+     hexadecimal-digit hexadecimal-digit hexadecimal-digit hexadecimal-digit
+   universal-character-name:
+     \u hex-quad
+     \U hex-quad hex-quad
+   preprocessing-token:
+     header-name
+     identifier
+     pp-number
+     character-literal
+     user-defined-character-literal
+     string-literal
+     user-defined-string-literal
+     preprocessing-op-or-punc
+     each non-white-space character that cannot be one of the above