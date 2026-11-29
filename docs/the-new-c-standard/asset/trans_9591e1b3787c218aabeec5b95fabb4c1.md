

solution to a hardware limitation (i.e., two software routines were provided to read and write individual bytes
in storage, using addresses constructed using this convention).

## 编码准则

Developers often assume more about the properties of the addresses of bytes than the *C* Standard requires
of an implementation support: for instance, the extent to which bytes are allocated at similar addresses (an
important consideration if performing relational operations on those addresses). The extent to which it is
possible to make assumptions about the addresses of bytes is discussed elsewhere.

## 示例

```c
1 #include <stdio.h>
2
3 extern short glob;
4
5 void f(void)
6 {
7 int working_g = glob;
8 /*
9  * Write out bytes, starting from least significant byte.
10 */
11 for (int g_index=0; g_index < sizeof(glob); g_index++)
12 {
13 unsigned char uc = (working_g & UCHAR_MAX);
14 fwrite(&uc, 1, 1, stdout);
15 working_g >>= CHAR_BIT;
16 }
17
18 /*
19  * Will the following generate least or most significant
20  * byte orderings? Could be same or different from above.
21 */
22 fwrite(&glob, sizeof(glob), 1, stdout);
23 }
```

- 55 **注 2** A byte is composed of a contiguous sequence of bits, the number of which is implementation-defined.

## 注释

Implementations where, for instance, the first four bits of a byte are separated from the second four bits by
a single bit that is not part of that byte are not permitted. The type **unsigned char** is specified to use all
the bits in its representation. The representational issues of this contiguous sequence of bits are discussed
elsewhere.

The number of bits must be at least 8, the minimum value of the CHAR_BIT macro.

## 常见实现

At the hardware level, storage can use one or more parity bits for error detection and correction (more than
one bit is required for this). These additional bits are not visible through the conventional storage access
mechanisms. Some hardware platforms do provide methods for accessing the bits in storage at the chip level.

- 56 The least significant bit is called the *low-order bit*.

**high-order bit**

the most significant bit is called the *high-order bit*.

## 注释

This defines the term *high-order bit*.

## 3.7

**character**
<abstract>

**character**
（抽象）用于数据组织、控制或表示的元素集合的成员

### 注释

This is the abstract definition of the term *character* (it is a very minor rewording of the definition given in ISO/IEC 2382-1:1993). The C-specific sense of the term *character* is given in the following (standard) sentence.

Characters are not created as stand-alone entities. Each is part of a larger whole, a character set. There are a large number of character sets (see Fischer[^4.9] for the history until 1968), one for almost every human language in the world. A character set provides another means of interpreting sequences of bits.

Characters are the smallest components of written languages that can have semantic value. The visible appearance of a character when it is displayed is called a *字形* (there are often many different possible glyphs that can be used to represent the same character). A single character may be representable in a single byte (usually an alphabetic character) or may require several bytes (a multibyte character, often representing what English speakers would call a symbol). A repertoire (set) of glyphs is called a *字体* (see Figure 792.17).

- 字形
- 字符 59
- 单字节 60
- 多字节 60

The C Standard defines the basic character set that it requires an implementation to support.

basic source character set 221

### C++

The C++ Standard does not define the term *character*; however, it does reference ISO/IEC 2382. Part 1, Clause 01.02.11, defines *character* using very similar wording to that given in the C Standard. The following might also be considered applicable.

17.1.2

> > 在子句 21、22 和 27 中，指任何对象，当按顺序处理时，可以表示文本。该术语不仅指 **char** 和 **wchar_t** 对象，还指任何可以由提供这些子句中定义的类型表示的值。

## 3.7.1

**character**
单字节

**character**
单字节字符 (C)；适合存放在字节中的位表示

### 注释

This is the C-specific definition of the term *character*. It is a little circular in that *byte* is defined in terms of a character. The definition of the term *character*, referring to it in the abstract sense, is given in the previous sentence. Members of the basic source character set are required to fit in a byte. By definition any other character that fits in a byte is a single-byte character.

- 字节 53
- 可寻址单元
- 基本源字符集 221

### C++

The C++ Standard does not define the term *character*. This term has different meanings in different application contexts and human cultures. In a language that supports overloading, it makes no sense to restrict the usage of this term to a particular instance.

## 编码准则

The terms character and byte are often used interchangeably by C developers. Changing developers' existing terminological habits may be very difficult, but this is not a reason why coding guideline documents should be sloppy in their use of terminology. Separating the two concepts can be helpful in highlighting potential problems associated with assuming particular representations for members of character sets (usually ASCII).

## 3.7.2

### 60 **多字节字符**

sequence of one or more bytes representing a member of the extended character set of either the source or the execution environment

### 注释

Multibyte characters are a means of representing characters from those character sets that contain more members than can be represented in a byte.[888] Somewhat confusingly the term extended character set is used by the C Standard to denote all supported character sets, not just the extended characters.

A multibyte character is usually made up of a sequence of bytes that can be generated by pressing keys on the commonly available keyboards. There is not usually an obvious correspondence between the sequence of byte values and the numeric value of a member of the execution character set (such a correspondence does exist for a wide character), but there is an algorithm (often specified using a finite state machine) for converting them to this execution character set value.

Note: The use of the term character in the C Standard excludes multibyte characters, unless explicitly stated otherwise. This convention is also followed in the non-C Standard material in this book.

### 常见实现

The sequence of bytes in a multibyte character often has no relationship to what a developer types on a keyboard. For instance, at one end of the scale UTF-8 is unrelated to keystrokes. At the other end, many European keyboards have dead keys so that the single-byte characters a-grave or i-circumflex might be typed as grave followed by a or circumflex followed by i.

The most commonly used encoding methods include ISO 2022, EUC (Extended Unix Code), Big Five, Shift-JIS, and ISO 10646. Lundel[888,889] covers East Asian characters and their representations and encodings in great detail.

> **61 注 扩展字符集是基本字符集的超集。**

### 注释

The definition of the terms basic character set and extended character set implies that they are disjoint sets.

## 3.7.3

### 62 **宽字符**

bit representation that fits in an object of type wchar_t, capable of representing any character in the current locale

### 注释

A wide character can be thought of as the execution-time representation of a multibyte character. It is a pattern of bits held in an object, of type wchar_t, much like a character is a pattern of bits. The wchar_t type often contains more than one byte, so it is capable of representing many more values. The bit representation of a particular character, held in an object of wchar_t type, can vary between locales.

Wide characters are best suited to be used when the numeric values of the characters are of importance, or when a fixed-size object is needed to manipulate character data.

### C++

The C++ Standard uses the term wide-character literal and wide-character sequences, 17.3.2.1.3.3, but does not define the term wide character.

