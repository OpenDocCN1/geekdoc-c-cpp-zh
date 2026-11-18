# Annex A (informative) Grammar summary [gram]

1 This summary of C++ syntax is intended to be an aid to comprehension. It is not an exact statement of the language. In particular, the grammar described here accepts a superset of valid C++ constructs. Disambiguation rules (6.8, 7.1, 10.2) must be applied to distinguish expressions from declarations. Further, access control, ambiguity, and type rules must be used to weed out syntactically valid but meaningless constructs.

# A.1 Keywords [gram.key]

1 New context-dependent keywords are introduced into a program by typedef (7.1.3), namespace (7.3.1), class (clause 9), enumeration (7.2), and template (clause 14) declarations.

+   typedef-name:
+     identifier
+   namespace-name:
+     original-namespace-name
+     namespace-alias
+   original-namespace-name:
+     identifier
+   namespace-alias:
+     identifier
+   class-name:
+     identifier
+     simple-template-id
+   enum-name:
+     identifier
+   template-name:
+     identifier

Note that a typedef-name naming a class is also a class-name (9.1).

# A.2 Lexical conventions [gram.lex]

+   hex-quad:
+     hexadecimal-digit hexadecimal-digit hexadecimal-digit hexadecimal-digit
+   universal-character-name:
+     \u hex-quad
+     \U hex-quad hex-quad