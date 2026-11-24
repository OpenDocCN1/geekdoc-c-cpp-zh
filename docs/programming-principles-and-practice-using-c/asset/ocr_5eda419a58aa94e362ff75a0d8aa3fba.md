# B.8.2 String

The standard library string class, `string`, is a specialization of a general string template `basic_string` for the character type `char`; that is, `string` is a sequence of `char`s:

| String operations |
| :--- |
| `s=s2` | Assign `s2` to `s`; `s2` can be a string or a C-style string. |
| `s+=x` | Append `x` at end of `s`; `x` can be a character, a string, or a C-style string |
| `s[i]` | Subscripting. |
| `s+=s2` | Concatenation; the result is a new string with the characters from `s` followed by the characters from `s2`. |
| `s==s2` | Comparison of string values; `s1` or `s2`, but not both, can be a C-style string. |
| `s!=s2` | Comparison of string values; `s` or `s2`, but not both, can be a C-style string. |
| `s<s2` | Lexicographical comparison of string values; `s` or `s2`, but not both, can be a C-style string. |
| `s<=s2` | Lexicographical comparison of string values; `s` or `s2`, but not both, can be a C-style string. |
| `s>s2` | Lexicographical comparison of string values; `s` or `s2`, but not both, can be a C-style string. |
| `s>=s2` | Lexicographical comparison of string values; `s` or `s2`, but not both, can be a C-style string. |
| `s.size()` | Number of characters in `s`. |
| `s.length()` | Number of characters in `s`. |
| `s.c_str()` | C-style string version (zero terminated) of characters in `s`. |
| `s.begin()` | Iterator to first character. |
| `s.end()` | Iterator to one beyond the end of `s`. |
| `s.insert(pos,x)` | Insert `x` before `s[pos]`; `x` can be a character, a string, or a C-style string. |
| `s.append(pos,x)` | Insert `x` after `s[pos]`; `x` can be a character, a string, or a C-style string. |
| `s.erase(pos)` | Remove the character in `s[pos]`. |
| `s.push_back(c)` | Append the character `c`. |
| `pos=s.find(x)` | Find `x` in `s`; `x` can be a character, a string, or a C-style string; `pos` is the index of the first character found, or `npos` (a position off the end of `s`). |
| `in>>s` | Read a word into `s` from `in`. |