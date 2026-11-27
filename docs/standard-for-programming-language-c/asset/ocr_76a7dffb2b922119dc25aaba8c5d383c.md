| Element | Value |
|---|---|
| rdbuf() | sb |
| tie() | 0 |
| rdstate() | goodbit if sb is not a null pointer, otherwise badbit. |
| exceptions() | goodbit |
| flags() | skipws \| dec |
| width() | 0 |
| precision() | 6 |
| fill() | widen( ' ' ) |
| getloc() | a copy of the value returned by locale() |
| iarray | a null pointer |
| parray | a null pointer |

# 27.5.5.3 Member functions

+   1. `basic_ostream<charT, traits>* tie() const;`
+      Returns: An output sequence that is tied to (synchronized with) the sequence controlled by the stream buffer.
+   
+   2. `basic_ostream<charT, traits>* tie(basic_ostream<charT, traits>* tiestr);`
+      Requires: If tiestr is not null, tiestr must not be reachable by traversing the linked list of tied stream objects starting from tiestr->tie().
+      Postconditions: tiestr == tie().
+      Returns: The previous value of tie().
+   
+   3. `basic_streambuf<charT, traits>* rdbuf() const;`
+      Returns: A pointer to the streambuf associated with the stream.
+   
+   4. `basic_streambuf<charT, traits>* rdbuf(basic_streambuf<charT, traits>* sb);`
+      Postconditions: sb == rdbuf().
+      Effects: Calls clear().
+      Returns: The previous value of rdbuf().
+   
+   5. `locale imbue(const locale& loc);`
+      Effects: Calls ios_base::imbue(loc) (27.5.3.3) and if rdbuf() != 0 then rdbuf()->pubimbue(loc) (27.6.3.2.1).
+      Returns: The prior value of ios_base::imbue().
+   
+   6. `char narrow(char_type c, char dfault) const;`
+      Returns: use_facet<ctype<char_type> >(getloc()).narrow(c, dfault)
+   
+   7. `char_type widen(char c) const;`
+      Returns: use_facet<ctype<char_type> >(getloc()).widen(c)
+   
+   8. `char_type fill() const;`