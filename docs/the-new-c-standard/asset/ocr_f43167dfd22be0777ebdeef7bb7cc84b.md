+   6.5.4.1. Evolution of terminology .................................... 790
+   6.5.4.2. Making the same semantic associations .................... 792
+   6.6. Abbreviating ............................................................ 793
+   6.7. Implementation and maintenance costs ............................ 797
+   6.8. Typing mistakes ........................................................ 798
+   6.9. Usability of identifier spelling recommendations ................ 799

# Commentary

From the developer’s point of view identifiers are the most important tokens in the source code. The reasons for this are discussed in the Coding guidelines section that follows.

# C90

Support for universal-character-name and “other implementation-defined characters” is new in C99.

# C++

The C++ Standard uses the term nondigit to denote an identifier-nondigit. The C++ Standard does not specify the use of other implementation-defined characters. This is because such characters will have been replaced in translation phase 1 and not be visible here.

# Other Languages

Some languages do not support the use of underscore, _, in identifiers. There is a growing interest from the users of different computer languages in having support for universal-character-name characters in identifiers. But few languages have gotten around to doing anything about it yet. What most other languages call operators can appear in identifiers in Scheme (but not as the first character). Java was the first well-known language to support universal-character-name characters in identifiers.

# Common Implementations

Some implementations support the use of the $ character in identifiers.

# Coding Guidelines

# 1 Introduction

# 1.1 Overview

This coding guideline section contains an extended discussion on the issues involved with reader’s use of identifier names, or spellings.7921 It also provides some recommendations that aim to prevent mistakes from being made in their usage.

Identifiers are the most important token in the visible source code from the program comprehension perspective. They are also the most common token (29% of the visible tokens in the .c files, with comma being the second most common at 9.5%), and they represent approximately 40% of all non-white-space characters in the visible source (comments representing 31% of the characters in the .c files).

From the developer’s point of view, an identifier’s spelling has the ability to represent another source of information created by the semantic associations it triggers in their mind. Developers use identifier spellings both as an indexing system (developers often navigate their way around source using identifiers) and as an aid to comprehending source code. From the translators point of view, identifiers are simply a meaningless sequence of characters that occur during the early stages of processing a source file. (The only operation it needs to be able to perform on them is matching identifiers that share the same spellings.)

The information provided by identifier names can operate at all levels of source code construct, from providing helpful clues about the information represented in objects at the level of C expressions (see Figure 792.1) to a means of encapsulating and giving context to a series of statements and declaration in

7921 Common usage is for the character sequence denoting an identifier to be called name; these coding guidelines often use the term spelling to prevent possible confusion.