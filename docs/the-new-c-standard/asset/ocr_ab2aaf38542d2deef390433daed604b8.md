# Coding Guidelines

Developers are aware of the line-oriented nature of preprocessing directives. However, no terminology (other than _preprocessing directive_, or simply _directive_) is commonly used.

These "lines" have no other syntactic significance, as all white space is equivalent except in certain situations during preprocessing (see the `#` character string literal creation operator in 6.10.3.2, for example).

# Commentary

All source file lines are processed during translation phase 4, either as directives or as token sequences to examine for possible macro replacement. However, the preprocessing directive _lines_ are deleted at the end of translation phase 4 and play no further role in translation.

A text line shall not begin with a # preprocessing token.

# Commentary

This is a requirement on the implementation. Syntactically a _text-line_ can start with a # (which is a preprocessing token). This requirement disambiguates the syntax by specifying that such an interpretation shall not be made by the implementation.

A non-directive shall not begin with any of the directive names appearing in the syntax.

# Commentary

This is a requirement on the implementation. Syntactically any sequence of _pp-tokens_ following a # preprocessing token can be a _non-directive_. This requirement disambiguates the syntax by specifying that such an interpretation (if one exists for the given sequence of preprocessing tokens) shall not be made by the implementation where there is another interpretation.

# C90

Explicit support for _non-directive_ is new in C99.

# C++

Explicit support for _non-directive_ is new in C99 and is not discussed in the C++ Standard.

When in a group that is skipped (6.10.1), the directive syntax is relaxed to allow any sequence of preprocessing tokens to occur between the directive name and the following new-line character.

# Commentary

This C sentence introduces the term _directive name_ to describe the preprocessing tokens that occur immediately after the # punctuator (they can be given the status of keywords).

The Committee recognized that the source code contained within a skipped group might still be under development (which is one reason for it being skipped). Given that comments do not nest, it may not be possible, or desirable, to use a comment to prevent translators analyzing the sequence of characters in detail. This relaxation of the syntax allows conditional inclusion directive to be used to bracket a sequence of lines that do not yet form a conforming sequence of _pp-tokens_.

```
1 #if WORKING_ON_IT
2
3   #if don't know what condition to put here yet
4   #endif
5
6 #endif
```

The directive name needs to be processed to handle any nested conditional preprocessing directives.