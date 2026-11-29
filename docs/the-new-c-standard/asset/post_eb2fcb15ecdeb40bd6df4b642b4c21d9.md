
### Usage

The visible form of the .c files contained 593 (.h 10) instances of two question marks (i.e., ??) in string literals that were not followed by a character that would have created a trigraph sequence.

Each ? that does not begin one of the trigraphs listed above is not changed.

### Commentary

Two ?s followed by any other character than those listed above is not a trigraph.

### Common Implementations

No implementation is known to define any other sequence of ?s to be replaced by other characters.

### Coding Guidelines

No other trigraph sequences are defined by the standard, have been notified for future addition to the standard, or used in known implementations. Placing restrictions on other uses of other sequences of ?s provides no benefit.

### EXAMPLE 1

```
    ??=define arraycheck(a,b) a??(b??) ??!??! b??(a??)
```

becomes

```
    #define arraycheck(a, b) a[b] || b[a]
```

### Commentary

This example was added by the response to DR #310 and is intended to show a common trigraph usage.

**EXAMPLE 2** The following source line

```
    printf("Eh???\n");
```

becomes (after replacement of the trigraph sequence ??/)

```
    printf("Eh?\n");
```

### Commentary

This illustrates the sometimes surprising consequences of trigraph processing.

## 5.2.1.2 Multibyte characters

The source character set may contain multibyte characters, used to represent members of the extended character set.

multibyte character source contain

### Commentary

The mapping from physical source file multibyte characters to the source character set occurs in translation phase 1. Whether multibyte characters are mapped to UCNs, single characters (if possible), or remain as multibyte characters depends on the model used by the implementation.

60 multibyte character translation phase

### C++

115 UCN models of

The representations used for multibyte characters, in source code, invariably involve at least one character that is not in the basic source character set:

> > Any source file character not in the basic source character set (2.2) is replaced by the universal-character-name that designates that character.

2.1p1

The C++ Standard does not discuss the issue of a translator having to process multibyte characters during translation. However, implementations may choose to replace such characters with a corresponding universal-character-name.

universal character names

### Other Languages

Most programming languages do not contain the concept of multibyte characters.

### Common Implementations

Support for multibyte characters in identifiers, using a shift state encoding, is sometimes seen as an extension. Support for multibyte characters in this context using UCNs is new in C99. The most common implementations have been created to support the various Japanese character sets.

### Coding Guidelines

The standard does not define how multibyte characters are to be represented. Any program that contains them is dependent on a particular implementation to do the right thing. Converting programs that existed before support for universal character names became available may not be economically viable.

Some coding guideline documents recommend against the use of characters that are not specified in the C Standard. Simply prohibiting multibyte characters because they rely on implementation-defined behavior ignores the cost/benefit issues applicable to the developers who need to read the source. These are complex issues for which your author has insufficient experience with which to frame any applicable guideline recommendations.

The execution character set may also contain multibyte characters, which need not have the same encoding as the source character set.

### Commentary

Multibyte characters could be read from a file during program execution, or even created by assigning byte values to contiguous array elements. These multibyte sequences could then be interpreted by various library functions as representing certain (wide) characters.

The execution character set need not be fixed at translation time. A program’s locale can be changed at execution time (by a call to the setlocale function). Such a change of locale can alter how multibyte characters are interpreted by a library function.

### C++

There is no explicit statement about such behavior being permitted in the C++ Standard. The C header <wchar.h> (specified in Amendment 1 to C90) is included by reference and so the support it defines for multibyte characters needs to be provided by C++ implementations.

### Other Languages

Most languages do not include library functions for handling multibyte characters.

### Coding Guidelines

Use of multibyte characters during program execution is an applications issue that is outside the scope of these coding guidelines.

For both character sets, the following shall hold:

### Commentary

This is a set of requirements that applies to an implementation. It is the minimum set of guaranteed requirements that a program can rely on.

### Coding Guidelines

The set of requirements listed in the following C-sentences is fairly general. Dealing with implementations that do not meet the requirements listed in these sentences is outside the scope of these coding guidelines.

- The basic character set shall be present and each character shall be encoded as a single byte.

### Commentary

This is a requirement on the implementation. It prevents an implementation from being purely multibyte-based. The members of the basic character set are guaranteed to always be available and fit in a byte.

222 basic character set
231 in a byte

### Common Implementations

An implementation that includes support for an extended character set might choose to define CHAR_BIT to be 16 (most of the commonly used characters in ISO 10646 are representable in 16 bits, can be in UTF-16; at least those likely to be encountered outside of academic research and the traditional Chinese writing on Hong Kong). Alternatively, an implementation may use an encoding where the members of the basic character set are representable in a byte, but some members of the extended character set require more than one byte for their encoding. One such representation is UTF-8.

216 extended character set
217 CHAR_BIT
218 basic character set
24 ISO 10646
25 UTF-16
26 UTF-8

- 242— The presence, meaning, and representation of any additional members is locale-specific.

### Commentary

On program startup the execution locale is the "C" locale. During execution it can be set under program control. The standard is silent on what the translation time locale might be.

### Common Implementations

The full ASCII character set is used by a large number of implementations.

### Coding Guidelines

It often comes as a surprise to developers to learn what characters the C Standard does not require to be provided by an implementation. Source code readability could be affected if any of these additional members appear within comments and cannot be meaningfully displayed. Balancing the benefits of using additional members against the likelihood of not being able to display them is a management issue. The use of any additional members during the execution of a program will be driven by the user requirements of the application. This issue is outside the scope of these coding guidelines.

- 243— A multibyte character set may have a *state-dependent encoding*, wherein each sequence of multibyte characters begins in an *initial shift state* and enters other locale-specific *shift states* when specific multibyte characters are encountered in the sequence.

multibyte character
state-dependent
encoding
shift state

### Commentary

State-dependent encodings are essentially finite state machines. When a state encoding, or any multibyte encoding, is being used the number of characters in a string literal is not the same as the number of bytes encountered before the null character. There is no requirement that the sequence of shift states and characters representing an extended character be unique.

There are situations where the visual appearance of two or more characters is considered to be a single character. For instance, using ISO 10646 as the example encoding, the two characters LATIN SMALL LETTER O (U+006F) followed by COMBINING CIRCUMFLEX ACCENT (U+0302) represent the graphic cluster ô (the ISO 10646 term [334] for what might be considered a *user character*); not the two characters o ̂. Some languages use graphic clusters that require more than one combining character; for instance, ô. Unicode (not ISO 10646) defines a canonical accent ordering to handle sequences of these combining characters. The so-called *combining characters* are defined to combine with the character that comes immediately before them in the character stream. For backwards compatibility with other character encodings, and ease of conversion, the ISO 10646 Standard provides explicit codes for some accent characters; for instance, LATIN SMALL LETTER O WITH CIRCUMFLEX (U+00F4) also denotes ô.

215 Extended characters
combining characters

A character that is capable of standing alone, the *o* above, is known as a *base character*. A character that modifies a base character, the *ô* above, is known as a *combining character* (the visible form of some combining characters are called *diacritic* characters). Most character encodings do not contain any combining characters, and those that do contain them rarely specify whether they should occur before or after the modified base

June 24, 2009

v 1.2
