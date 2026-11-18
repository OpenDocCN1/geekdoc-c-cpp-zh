is zero. Additionally, the value 0 is used to represent an empty bitmask, in which no bitmask elements are set.

The following terms apply to objects and values of bitmask types:

+   - (4.1) — To set a value Y in an object X is to evaluate the expression X |= Y.
+   - (4.2) — To clear a value Y in an object X is to evaluate the expression X &= ~ Y.
+   - (4.3) — The value Y is set in the object X if the expression X & Y is nonzero.

# 20.4.2.1.5 Character sequences [character.seq]

The C standard library makes widespread use of characters and character sequences that follow a few uniform conventions:

+   - (1.1) — A letter is any of the 26 lowercase or 26 uppercase letters in the basic execution character set.
+   - (1.2) — The decimal-point character is the (single-byte) character used by functions that convert between a (single-byte) character sequence and a value of one of the floating-point types. It is used in the character sequence to denote the beginning of a fractional part. It is represented in Clauses 21 through 33 and Annex D by a period, ’.’, which is also its value in the "C" locale, but may change during program execution by a call to setlocale(int, const char*), or by a change to a locale object, as described in Clauses 25.3 and 30.
+   - (1.3) — A character sequence is an array object (11.3.4) A that can be declared as T A[N], where T is any of the types char, unsigned char, or signed char (6.9.1), optionally qualified by any combination of const or volatile. The initial elements of the array have defined contents up to and including an element determined by some predicate. A character sequence can be designated by a pointer value S that points to its first element.

# 20.4.2.1.5.1 Byte strings [byte.strings]

+   - 1 A null-terminated byte string, or NTBS, is a character sequence whose highest-addressed element with defined content has the value zero (the terminating null character); no other element in the sequence has the value zero.
+   - 2 The length of an NTBS is the number of elements that precede the terminating null character. An empty NTBS has length of zero.
+   - 3 The value of an NTBS is the sequence of values of the elements up to and including the terminating null character.
+   - 4 A static NTBS is an NTBS with static storage duration.

# 20.4.2.1.5.2 Multibyte strings [multibyte.strings]

+   - 1 A null-terminated multibyte string, or NTMBS, is an NTBS that constitutes a sequence of valid multibyte characters, beginning and ending in the initial shift state.
+   - 2 A static NTMBS is an NTMBS with static storage duration.

# 20.4.2.2 Functions within classes [functions.within.classes]

+   - 1 For the sake of exposition, Clauses 21 through 33 and Annex D do not describe copy/move constructors, assignment operators, or (non-virtual) destructors with the same apparent semantics as those that can

162) declared in <clocale> (25.5).
163) Many of the objects manipulated by function signatures declared in <cstring> (24.5) are character sequences or NTBSs. The size of some of these character sequences is limited by a length value, maintained separately from the character sequence.
164) A null-terminated byte string, or NTBS, is a static NTBS.
165) An NTBS that contains characters only from the basic execution character set is also an NTMBS. Each multibyte character then consists of a single byte.