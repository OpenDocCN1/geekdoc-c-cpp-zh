252 The *active position* is that location on a display device where the next character output by the `fputc` function would appear.

# **Commentary**

This defines the term *active position*; however, the term *current cursor position* is more commonly used by developers.

The wide character output functions act as if `fputc` is called.

# **C++**

C++ has no concept of active position. The `fputc` function appears in “Table 94” as one of the functions supported by C++.

# **Other Languages**

Most languages don’t get involved in such low-level I/O details.

253 The intent of writing a printing character (as defined by the `isprint` function) to a display device is to display a graphic representation of that character at the active position and then advance the active position to the next position on the current line.

# **Commentary**

The standard specifies an intent, not a requirement. Some devices produce output that cannot be erased later (e.g., printing to paper) while other devices always display the last character output at a given position (e.g., VDUs). The ability of printers to display two or more characters at the same position is sometimes required. For instance, programs wanting to display the ô character on a wide variety of printers might generate the sequence `o`, backspace, `^` (all of these characters are contained in the invariant subset of ISO 646).

The intended behavior describes the movement of the active position, not the width of the character displayed. There is nothing in this definition to prevent the writing of one character affecting previously written characters (which can occur in Arabic). This specification implies that the positions are a fixed width apart.

The graphic representation of a character is known as a *glyph*.

# **C++**

The C++ Standard does not discuss character display semantics.

# **Common Implementations**

In some oriental languages, character glyphs can usually be organized into two groups, one being twice the width as the other. Implementations in these environments often use a fixed width for each glyph, creating empty spaces between some glyph pairs.

Some orthographies, which use an alphabetic representation, contain single characters that use what appears to be two characters in their visual representation. For instance, the character denoted by the Unicode value U+00E6 is æ, and the character denoted by the Unicode code value U+01C9 is lj. Both representations are considered to be a single character (the former is also a single letter, while the latter is two letters).

# **Coding Guidelines**

The concept of active position is useful for describing the basic set of operations supported by the C Standard. The applications’ requirements for displaying characters may, or may not, be feasible within the functionality provided by the standard; this is a top-level application design issue. How characters appear on a display device is an application user interface issue that is outside the scope of this book.

254 The direction of writing is locale-specific.