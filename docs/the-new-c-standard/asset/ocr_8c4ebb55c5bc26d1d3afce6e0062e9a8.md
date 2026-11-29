5.2.1.2 Multibyte characters

243

# **Commentary**

This is a requirement on the implementation. It prevents an implementation from being purely multibyte-based. The members of the basic character set are guaranteed to always be available and fit in a byte.

222 basic character set 
231 in a byte

# **Common Implementations**

An implementation that includes support for an extended character set might choose to define CHAR_BIT to be 16 (most of the commonly used characters in ISO 10646 are representable in 16 bits, can be in UTF-16; at least those likely to be encountered outside of academic research and the traditional Chinese writing on Hong Kong). Alternatively, an implementation may use an encoding where the members of the basic character set are representable in a byte, but some members of the extended character set require more than one byte for their encoding. One such representation is UTF-8.

216 extended character set 
217 CHAR_BIT 
218 basic character set 
24 ISO 10646 
25 UTF-16 
26 UTF-8

242— The presence, meaning, and representation of any additional members is locale-specific.

# **Commentary**

On program startup the execution locale is the "C" locale. During execution it can be set under program control. The standard is silent on what the translation time locale might be.

# **Common Implementations**

The full ASCII character set is used by a large number of implementations.

# **Coding Guidelines**

It often comes as a surprise to developers to learn what characters the C Standard does not require to be provided by an implementation. Source code readability could be affected if any of these additional members appear within comments and cannot be meaningfully displayed. Balancing the benefits of using additional members against the likelihood of not being able to display them is a management issue. The use of any additional members during the execution of a program will be driven by the user requirements of the application. This issue is outside the scope of these coding guidelines.

243— A multibyte character set may have a *state-dependent encoding*, wherein each sequence of multibyte characters begins in an *initial shift state* and enters other locale-specific *shift states* when specific multibyte characters are encountered in the sequence.

multibyte character 
state-dependent 
encoding 
shift state

# **Commentary**

State-dependent encodings are essentially finite state machines. When a state encoding, or any multibyte encoding, is being used the number of characters in a string literal is not the same as the number of bytes encountered before the null character. There is no requirement that the sequence of shift states and characters representing an extended character be unique.

There are situations where the visual appearance of two or more characters is considered to be a single character. For instance, using ISO 10646 as the example encoding, the two characters LATIN SMALL LETTER O (U+006F) followed by COMBINING CIRCUMFLEX ACCENT (U+0302) represent the graphite cluster ô (the ISO 10646 term [334] for what might be considered a *user character*); not the two characters o ̂. Some languages use graphite clusters that require more than one combining character; for instance, ô. Unicode (not ISO 10646) defines a canonical accent ordering to handle sequences of these combining characters. The so-called *combining characters* are defined to combine with the character that comes immediately before them in the character stream. For backwards compatibility with other character encodings, and ease of conversion, the ISO 10646 Standard provides explicit codes for some accent characters; for instance, LATIN SMALL LETTER O WITH CIRCUMFLEX (U+00F4) also denotes ô.

215 Extended characters 
combinining characters

A character that is capable of standing alone, the *o* above, is known as a *base character*. A character that modifies a base character, the *ô* above, is known as a *combining character* (the visible form of some combining characters are called *diacritic* characters). Most character encodings do not contain any combining characters, and those that do contain them rarely specify whether they should occur before or after the modified base

June 24, 2009

v 1.2