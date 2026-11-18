directive causes the named header or source file to be processed from phase 1 through phase 4, recursively. All preprocessing directives are then deleted.

+   5. Each source character set member in a character literal or a string literal, as well as each escape sequence and *universal-character-name* in a character literal or a non-raw string literal, is converted to the corresponding member of the execution character set (5.13.3, 5.13.5); if there is no corresponding member, it is converted to an implementation-defined member other than the null (wide) character.[14]

+   6. Adjacent string literal tokens are concatenated.

+   7. White-space characters separating tokens are no longer significant. Each preprocessing token is converted into a token (5.6). The resulting tokens are syntactically and semantically analyzed and translated as a translation unit. [Note: The process of analyzing and translating the tokens may occasionally result in one token being replaced by a sequence of other tokens (17.2). — *end note*] [Note: Source files, translation units and translated translation units need not necessarily be stored as files, nor need there be any one-to-one correspondence between these entities and any external representation. The description is conceptual only, and does not specify any particular implementation. — *end note*]

+   8. Translated translation units and instantiation units are combined as follows: [Note: Some or all of these may be supplied from a library. — *end note*] Each translation unit is examined to produce a list of required instantiations. [Note: This may include instantiations which have been explicitly requested (17.7.2). — *end note*] The definitions of the required templates are located. It is implementation-defined whether the source of the translation units containing these definitions is required to be available. [Note: An implementation could encode sufficient information into the translated translation unit so as to ensure the source is not required here. — *end note*] All the required instantiations are performed to produce *instantiation units*. [Note: These are similar to translated translation units, but contain no references to uninstantiated templates and no template definitions. — *end note*] The program is ill-formed if any instantiation fails.

+   9. All external entity references are resolved. Library components are linked to satisfy external references to entities not defined in the current translation. All such translator output is collected into a program image which contains information needed for execution in its execution environment.

# 5.3 Character sets [lex.charset]

+   1 The *basic source character set* consists of 96 characters: the space character, the control characters representing horizontal tab, vertical tab, form feed, and new-line, plus the following 91 graphical characters:[15]

```
a b c d e f g h i j k l m n o p q r s t u v w x y z
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
0 1 2 3 4 5 6 7 8 9
_ { } [ ] # ( ) < > % : ; . ? * + - / ^ & | ~ ! = , \ " '
```

+   2 The *universal-character-name* construct provides a way to name other characters.
+   
+   hex-quad:
+   hexadecimal-digit hexadecimal-digit hexadecimal-digit hexadecimal-digit
+   
+   universal-character-name:
+   \u hex-quad
+   \U hex-quad hex-quad

The character designated by the *universal-character-name* \UNNNNNNN is that character whose character short name in ISO/IEC 10646 is NNNNNNNN; the character designated by the *universal-character-name* \uNNNN

[14] An implementation need not convert all non-corresponding source characters to the same execution character.

[15] The glyphs for the members of the basic source character set are intended to identify characters from the subset of ISO/IEC 10646 which corresponds to the ASCII character set. However, because the mapping from source file characters to the source character set (described in translation phase 1) is specified as implementation-defined, an implementation is required to document how the basic source characters are represented in source files.