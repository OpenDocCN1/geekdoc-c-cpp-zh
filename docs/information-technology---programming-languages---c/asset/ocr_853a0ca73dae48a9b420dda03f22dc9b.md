# Table 128 — basic_ios::init() effects

| Element | Value |
|---|---|
| rdbuf() | sb |
| tie() | 0 |
| rdstate() | goodbit if sb is not a null pointer, otherwise badbit. |
| exceptions() | goodbit |
| flags() | skipws \| dec |
| width() | 0 |
| precision() | 6 |
| fill() | widen( ' ' ); |
| getloc() | a copy of the value returned by locale() |
| iarray | a null pointer |
| parray | a null pointer |

+   1 Returns: An output sequence that is tied to (synchronized with) the sequence controlled by the stream buffer.
+   `basic_ostream<charT,traits>* tie(basic_ostream<charT,traits>* tiestr);`
+   2 Requires: If tiestr is not null, tiestr must not be reachable by traversing the linked list of tied stream objects starting from tiestr->tie().
+   3 Postcondition: tiestr == tie().
+   4 Returns: The previous value of tie().
+   `basic_streambuf<charT,traits>* rdbuf() const;`
+   5 Returns: A pointer to the streambuf associated with the stream.
+   `basic_streambuf<charT,traits>* rdbuf(basic_streambuf<charT,traits>* sb);`
+   6 Postcondition: sb == rdbuf().
+   7 Effects: Calls clear().
+   8 Returns: The previous value of rdbuf().
+   `locale imbue(const locale& loc);`
+   9 Effects: Calls ios_base::imbue(loc) (27.5.3.3) and if rdbuf()!=0 then rdbuf()->pubimbue(loc) (27.6.3.2.1).
+   10 Returns: The prior value of ios_base::imbue().
+   `char narrow(char_type c, char dfault) const;`
+   11 Returns: use_facet< ctype<char_type> >(getloc()).narrow(c,dfault)
+   `char_type widen(char c) const;`
+   12 Returns: use_facet< ctype<char_type> >(getloc()).widen(c)
+   `char_type fill() const;`
+   13 Returns: The character used to pad (fill) an output conversion to the specified field width.

# § 27.5.5.3