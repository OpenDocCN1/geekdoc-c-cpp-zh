**high-order bit**

the most significant bit is called the *high-order bit*.

# Commentary

This defines the term *high-order bit*.

# 3.7

**character**
<abstract>

**character**
(abstract) member of a set of elements used for the organization, control, or representation of data

# Commentary

This is the abstract definition of the term *character* (it is a very minor rewording of the definition given in ISO/IEC 2382-1:1993). The C-specific sense of the term *character* is given in the following (standard) sentence.

Characters are not created as stand-alone entities. Each is part of a larger whole, a character set. There are a large number of character sets (see Fischer[^4.9] for the history until 1968), one for almost every human language in the world. A character set provides another means of interpreting sequences of bits.

Characters are the smallest components of written languages that can have semantic value. The visible appearance of a character when it is displayed is called a *glyph* (there are often many different possible glyphs that can be used to represent the same character). A single character may be representable in a single byte (usually an alphabetic character) or may require several bytes (a multibyte character, often representing what English speakers would call a symbol). A repertoire (set) of glyphs is called a *font* (see Figure 792.17).

glyph

character 59
single-byte 60
multibyte 60

The C Standard defines the basic character set that it requires an implementation to support.

basic source character set 221

# C++

The C++ Standard does not define the term *character*; however, it does reference ISO/IEC 2382. Part 1, Clause 01.02.11, defines *character* using very similar wording to that given in the C Standard. The following might also be considered applicable.

17.1.2

> > in clauses 21, 22, and 27, means any object which, when treated sequentially, can represent text. The term does not only mean **char** and **wchar_t** objects, but any value that can be represented by a type that provides the definitions provided in these clauses.

# 3.7.1

**character**
single-byte

**character**
single-byte character (C); bit representation that fits in a byte

# Commentary

This is the C-specific definition of the term *character*. It is a little circular in that *byte* is defined in terms of a character. The definition of the term *character*, referring to it in the abstract sense, is given in the previous sentence. Members of the basic source character set are required to fit in a byte. By definition any other character that fits in a byte is a single-byte character.

byte 53
addressable unit

basic source character set 221

# C++

The C++ Standard does not define the term *character*. This term has different meanings in different application contexts and human cultures. In a language that supports overloading, it makes no sense to restrict the usage of this term to a particular instance.

# Coding Guidelines

The terms character and byte are often used interchangeably by C developers. Changing developers' existing terminological habits may be very difficult, but this is not a reason why coding guideline documents should