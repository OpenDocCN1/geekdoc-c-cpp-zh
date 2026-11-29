**C++**

In **C++** all characters are mapped to the source character set in translation phase 1. Any shift state encoding will not exist after translation phase 1, so the C requirement is not applicable to **C++** source files.

# Coding Guidelines

The fact that many multibyte sequences are created automatically, by an editor, can make it very difficult for a developer to meet this requirement. A developer is unlikely to intentionally end a preprocessing token, created using a multibyte sequence, in other than the initial state. A coding guideline is unlikely to be of benefit.

An identifier, comment, string literal, character constant, or header name shall consist of a sequence of valid multibyte characters.

# Commentary

What is a valid multibyte character? This decision can only be made by a translator, should it chose to accept multibyte characters.

In C90 it was relatively easy to lexically process a source file containing multibyte characters. The context in which these characters occurred often meant that a lexer simply had to look for the character that terminated the kind of token being processed (unless that character occurred as part of a multibyte character).

Identifier tokens do not have a single termination character. This means that it is not possible to generalise support for multibyte characters in identifiers across all translators. It is possible that source containing a multibyte character identifier supported by one translator will cause another translator to issue a diagnostic.

# C99

Support for multibyte characters in identifiers is new in C99.

**C++**

In **C++** all characters are mapped to the source character set in translation phase 1. Any shift state encoding will not exist after translation phase 1, so the C requirement is not applicable to **C++** source files.

# Coding Guidelines

In some cases source files can contain multibyte characters and be translated by translators that have no knowledge of the structure of these multibyte characters. The developer is relying on the translator ignoring them in comments containing their native language, or simply copying the character sequence in a string literal into the program image. In other cases, for instance identifiers, knowledge of the encoding used for the multibyte character set is likely to be needed by a translator.

Ensuring that a translator capable of handling any multibyte characters occurring in the used, is a configuration-management issue that is outside the scope of these coding guidelines.

# 5.2.2 Character display semantics

# Commentary

There is no guarantee that a character display will exist on any hosted implementation. If such a device is supported by an implementation, this clause specifies its attributes.

**C++**

Clause 18 mentions “display as a wstring” in Notes. But, there is no other mention of display semantics anywhere in the standard.

# Common Implementations

Most Unix-based environments contain a database of terminal capabilities, the so-called *terminfo* database.[1332] This database provides information to the host on a large number of terminal capabilities and characteristics. Knowing the display device currently being used (this usually relies on the user setting an environment variable) enables the database to be queried for device attribute information. This information can then be used by an application to handle its output to display devices. There is a similar database of information on printer characteristics.