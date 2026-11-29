# 36.3.7 The find Family

There is a bewildering variety of functions for finding substrings. As usual, find() searches from s.begin() onward, whereas rfind() searches backward from s.end().

The find functions use

string::npos (“not a position”) to represent “not found.”

# **basic_string<C,Tr,A> Find Element (§iso.21.4.7.2)**

x can be a character, a string, or a C-style string. All operations are noexcept pos=s.find(x)

Find x in s; pos is the index of the first character found or string::npos pos=s.find(x,pos2) pos=find(basic_string(s,pos2)

pos=s.find(p,pos2,n) pos=s.find(basic_string{p,n},pos2)

pos=s.rfind(x,pos2)

Find x in s[0:pos2); pos is the position of the first character of the x closest to the end of s or string::npos

pos=s.rfind(x) pos=s.rfind(p,string::npos)

pos=s.rfind(p,pos2,n) pos=s.rfind(basic_string{p,n},pos2)

For example:

```
void f()
```