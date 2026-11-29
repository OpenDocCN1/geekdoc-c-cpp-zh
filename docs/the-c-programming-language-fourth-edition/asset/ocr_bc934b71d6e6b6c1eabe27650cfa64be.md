A call narrow(b,e,def,v) takes each character in the range [b:e) and places
a narrowed version in the corresponding position in the array v.

The general idea is that narrow() converts from a larger character set to a
smaller one and that widen() performs the inverse operation. For a
character c from the smaller character set, we expect: c ==
narrow(widen(c,0)) // not guaranteed

This is true provided that the character represented by c has only one
representation in “the smaller character set.” However, that is not
guaranteed. If the characters represented by a char are not a subset of those
represented by the larger character set (C), we should expect anomalies and
potential problems with code treating characters generically.

Similarly, for a character ch from the larger character set, we might expect:
widen(narrow(ch,def)) == ch || widen(narrow(ch,def)) == widen(def)
// not guaranteed

However, even though this is often the case, it cannot be guaranteed for a
character that is represented by several values in the larger character set but
only once in the smaller character set. For example, a digit, such as 7, often
has several separate representations in a large character set. The reason for
that is typically that a large character set has several conventional character
sets as subsets and that the characters from the smaller sets are replicated
for ease of conversion.

For every character in the basic source character set (§6.1.2), it is
guaranteed that widen(narrow(ch_lit,0)) == ch_lit

For example:

ptg10564057

widen(narrow('x',0)) == 'x'

The narrow() and widen() functions respect character classifications
wherever possible. For example, if is(alpha,c), then