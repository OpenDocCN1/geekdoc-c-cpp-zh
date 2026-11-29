regex<C,Tr> Matches and Submatches (continued) (§iso.28.9, §iso.28.10)

| | | |
| --- | --- | --- |
| p=m.begin() | p points to the first sub_match of m | |
| p=m.end() | p points to the one-beyond-the-last sub_match of m | |
| p=m.cbegin() | p points to the first sub_match of m (const iterator) | |
| p=m.cend() | p points to the one-beyond-the-last sub_match of m (const iterator) | |
| a=m.get_allocator() | a is m’s allocator | |
| m.swap(m2) | Exchange the states of m and m2 | |
| m==m2 | Are the values of sub_matches of m and m2 equal? | |
| m!=m2 | !(m==m2) | |

We can subscript a regex_match to access a sub_match, for example, m[1]. If a subscript, i, refers to a nonexistent sub_match, the result of m[i] represents an unmatched sub_match. For example:

```
void test()
{
regex pat ("(AAAA)(BBB)?");
string s = "AAAA";
smatch m;
regex_search(s,m,pat);

cout << boolalpha;
cout << m[0].matched << "\n"; // true: we found a match
cout << m[1].matched << "\n"; // true: there was a first sub_match
cout << m[2].matched << "\n"; // false: no second sub_match
cout << m[3].matched << "\n"; // false: there couldn't be a third sub_match for pat
}
```

# ## 37.2.2 Formatting

In regex_replace(), formatting is done using a format() function:

regex<C,Tr> Formatting (§iso.28.10.5)
Formatting is controlled by match_flag type options

| | | |
| --- | --- | --- |
| out=m.format(out, b,e,flags) | Copy [b,e) to out; substituting submatches from m for format characters | |
| out=m.format(out, b,e) | out=m.format(out,b,e,regex_constants::format_default) | |
| out=m.format(out,fm t,flags) | out=m.format(out,begin(fmt),end(fmt),flags); fmt can be a basic_string or a C-style string | |
| out=m.format(out,fm t) | out=m.format(out,fm t,regex_constants::format_default) | |
| s=m.format(fm t,flags) | Construct s as a copy of fm t; substituting submatches from m for format characters; fm t can be a basic_string or a C-style string | |
| s=m.format(fm t) | s=m.format(fm t,regex_constants::format_default) | |

Formats can contain formatting characters: