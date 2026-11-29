m.swap(m2)

Exchange the states of m and m2

m==m2

Are the values of sub_matches of m and m2 equal?

m!=m2 !(m==m2)

We can subscript a regex_match to access a sub_match, for example, m[i]. If a subscript, i, refers to a nonexistent sub_match, the result of m[i] represents an unmatched sub_match. For example: void test()

```
{
regex pat ("(AAAA)(BBB)?");
string s = "AAAA";
smatch m;
regex_search(s,m,pat);
cout << boolalpha;
cout << m[0].matched << '\n';
// true: we found a match
cout << m[1].matched << '\n';
// true: there was a first sub_match
cout << m[2].matched << '\n';
// false: no second sub_match
cout << m[3].matched << '\n';
```