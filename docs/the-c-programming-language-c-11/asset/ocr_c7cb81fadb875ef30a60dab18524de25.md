| regex_traits<C> Operations (§iso.28.7) |
| --- |
| regex_traits tr (); | Make a default regex_traits<C> |
| n=length(p) | n is the number of characters in the C-style string p; |
| m=char_traits<C>::length(); static | m=char_traits<C>::length(); static |
| c2=tr.translate(c) | c2=c, that is, a no-op |
| c2=tr.translate_nocase(c) | use facet<ctype<C>>(getloc()).tolower(c); §39.4.5 |
| s=tr.transform(b,e) | s is a string that can be used to compare [b,e) to others strings; §39.4.1 |
| s=tr.transform_primary(b,e) | s is a string that can be used to compare [b,e) to others strings; ignore case; §39.4.1 |
| s=tr.lookup_collatename(b,e) | s is the string name of the collating element named [b,e) or the empty string |
| m=tr.lookup_classname(b,e,ign) | m is the string name of the classification mask for the character classification named [b,e); ignore case if ign==true |
| m=tr.lookup_classname(b,e) | m=tr.lookup_classname(b,e,false) |
| tr.istype(c,m) | Is c classified as an ? m is a class_type |
| i=tr.value(c,b) | i is the integer value represented by c in base b; b must be 8, 10, or 16 |
| loc2=tr.imbue(loc) | Set tr's locale to loc; loc2 is tr's previous locale |
| loc=tr.getloc() | loc is tr's locale |

A transform is used to generate strings for fast comparisons in pattern-matching implementations. A classification name is one of the character classifications listed in §37.1.1, such as alpha, s, and xdigit.

# 37.6 Advice

+   [1] Use regex for most conventional uses of regular expressions; §37.1.
+   [2] The regular expression notation can be adapted to match various standards; §37.1.1, §37.2.
+   [3] The default regular expression notation is that of ECMAScript; §37.1.1.
+   [4] For portability, use the character class notation to avoid nonstandard abbreviations; §37.1.1.
+   [5] Be restrained; regular expressions can easily become a write-only language; §37.1.1.
+   [6] Prefer raw string literals for expressing all but the simplest patterns; §37.1.1.
+   [7] Note that \v allows you to express a subpattern in terms of a previous subpattern; §37.1.1.
+   [8] Use ? to make patterns "lazy"; §37.1.1, §37.2.1.
+   [9] regex can use ECMAScript, POSIX, awk, grep, and egrep notation; §37.2.
+   [10] Keep a copy of the pattern string in case you need to output it; §37.2.
+   [11] Use regex_search() for looking at streams of characters and regex_match() to look for fixed layouts; §37.3.2, §37.3.1.