n2=s.compare(pos,n,p,n2)
n2=basic_string{s,pos,n}.compare(basic_string{p,n2}); ptg10564057
p is a C-style string
For example:

```
void f()
{
string s = "Mary had a little lamb";
string s2 = s.substr(0,4);
// s2 == "Mary"
auto i1 = s.compare(s2);
// i1 is positive
auto i2 = s.compare(0,4,s2);
// i2==0
}
```

This explicit use of constants to denote positions and lengths is brittle and error-prone.

# Section 36.4

Advice

1049

# 36.4 Advice

[1]