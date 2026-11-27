following elements:

+   - delim.
+   - Each character in s. If the character to be output is equal to escape or delim, as determined by traits_type::eq, first output escape.
+   - delim.

Let x be the number of elements initially in seq. Then padding is determined for seq as described in 27.7.5.2.1, seq is inserted as if by calling out.rdbuf()->sputn(seq, n), where n is the larger of out.width() and x, and out.width(0) is called. The expression out << quoted(s, delim, escape) shall have type basic_ostream<charT, traits>& and value out.

```
template <class charT, class traits, class Allocator>
unspecified quoted(basic_string<charT, traits, Allocator>& s,
charT delim = charT('"'), charT escape = charT('\\'));

```

Returns: An object of unspecified type such that:

+   - If in is an instance of basic_iostream with member types char_type and traits_type the same as charT and traits, respectively, then the expression in >> quoted(s, delim, escape) behaves as if it extracts the following characters from in using operator>>(basic_istream<charT, traits>&, charT&) (27.7.4.2.3) which may throw ios_base::failure (27.5.3.1.1):
+     - If the first character extracted is equal to delim, as determined by traits_type::eq, then:
+       - Turn off the skipws flag.
+       - s.clear()
+       - Until an unescaped delim character is reached or !in, extract characters from in and append them to s, except that if an escape is reached, ignore it and append the next character to s.
+       - Discard the final delim character.
+       - Restore the skipws flag to its original value.
+     - Otherwise, in >> s.
+   - If out is an instance of basic_ostream with member types char_type and traits_type the same as charT and traits, respectively, then the expression out << quoted(s, delim, escape) behaves as specified for the const basic_string<charT, traits, Allocator>& overload of the quoted function.

The expression in >> quoted(s, delim, escape) shall have type basic_istream<charT, traits>& and value in. The expression out << quoted(s, delim, escape) shall have type basic_ostream<charT, traits>& and value out.

# 27.8 String-based streams [string.streams]

# 27.8.1 Header <sstream> synopsis [sstream.syn]

```
namespace std {
template <class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_stringbuf;

using stringbuf = basic_stringbuf<char>;
using wstringbuf = basic_stringbuf<wchar_t>;

template <class charT, class traits = char_traits<charT>>,

```