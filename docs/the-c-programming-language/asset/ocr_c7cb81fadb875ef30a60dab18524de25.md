| | **<u>regex_traits</u><C> Operations (§10.28.7)** | |
| --- | --- | --- |
| **regex_traits** <b>t</b> {}; | Make a default **regex_traits**<C> | |
| <b>n</b> = length( <b>p</b> ) | <b>n</b> is the number of characters in the C-style string <b>p</b>; <b>n</b> = char_traits<C> :: length( ); static | |
| c2 = tr.translate( c )<br />c2 = tr.translate_nocase( c )<br />s = tr.transform( b , e ) | <b>c2</b> = <b>c</b> , that is, a no-op<br /><b>use</b> facet<C> <C> >= <C> >= ( getloc( ) , tolower( ) ; $39.4.5<br /><b>s</b> is a string that can be used to compare [ <b>b</b>: <b>e</b> ] to others strings; $39.4.1 | |
| s = tr.transform_primary( b , e ) | <b>s</b> is a string that can be used to compare [ <b>b</b>: <b>e</b> ] to others strings; ignore case; $39.4.1 | |
| s = tr.lookup_collatename( b , e ) | <b>s</b> is the **string** name of the collating element named [ <b>b</b>: <b>e</b> ] or the empty string | |
| m = tr.lookup_classname( b , e , ign ) | <b>m</b> is the string name of the classification mask for the character classification named [ <b>b</b>: <b>e</b> ] ; ignore case if <b>ign</b> = true | |
| m = tr.lookup_classname( b , e ) | <b>m</b> = tr.lookup_classname( b , e , false ) | |
| tr.istype( c , m )<br />i = tr.value( c , b ) | I <b>c</b> classified as an <b>m</b> ? <b>m</b> is a **class_type** | |
|  | i is the integer value represented by <b>c</b> in base <b>b</b>; <b>b</b> must be 8 , 10 , or 16 | |
| loc2 = tr.imbue( loc )<br />loc = tr.getloc( ) | Set <b>tr</b> ’ s locale to <b>loc</b> ; <b>loc2</b> is <b>tr</b> ’ s previous locale<br /><b>loc</b> is <b>tr</b> ’ s locale | |

A transform is used to generate strings for fast comparisons in pattern-matching implementations.
A classification name is one of the character classifications listed in $37.1.1 , such as **alpha** , **s** , and **xdigit** .

# **37.6** Advice

+   [1] Use **regex** for most conventional uses of regular expressions; $37.1 .
+   [2] The regular expression notation can be adjusted to match various standards; $37.1.1 , $37.2 .
+   [3] The default regular expression notation is that of ECMAScript; $37.1.1 .
+   [4] For portability, use the character class notation to avoid nonstandard abbreviations; $37.1.1 .
+   [5] Be restrained; regular expressions can easily become a write-only language; $37.1.1 .
+   [6] Prefer raw string literals for expressing all but the simplest patterns; $37.1.1 .
+   [7] Note that **V** allows you to express a subpattern in terms of a previous subpattern; $37.1.1 .
+   [8] Use **?** to make patterns “lazy”; $37.1.1 , $37.2.1 .
+   [9] **regex** can use ECMAScript, POSIX, awk, grep, and egrep notation; $37.2 .
+   [10] Keep a copy of the pattern string in case you need to output it; $37.2 .
+   [11] Use **regex_search** for looking at streams of characters and **regex_match** to look for fixed layouts; $37.3.2 , $37.3.1 .