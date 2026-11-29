
For example:

```cpp
void add_middle(string& s, const string& middle)
// add middle name
{
    auto p = s.find(' ');
    s.insert(p, ' '+middle);
}
```

```cpp
void test()
{
    string dmr = "Dennis Ritchie";
    add_middle(dmr,"MacAlistair");
    cout << dmr << "\n";
}
```

As for vectors, append()ing (adding characters at the end) is typically more efficient than insert()ing elsewhere.

In the following, I use s[b:e) to denote a sequence of elements [b:e) in s:

### basic_string<C,Tr,A> Replace (§iso.21.4.6.6) (continues)

All operations return the string to which they are applied.

```cpp
s.replace(pos,n,s2,pos2,n2)
```

Replace s[pos:pos+n) with s2[pos2:pos2+n2).

```cpp
s.replace(pos,n,p,n2)
```

Replace s[pos:pos+n) with [p:p+n2).

s2 is a string or a C-style string

```cpp
s=s.replace(pos,n,s2)
```

Replace s[pos:pos+n) with s2;

s2 is a string or a C-style string

```cpp
s.replace(pos,n,n2,c)
```

Replace s[pos:pos+n) with n2 copies of the character c.

### basic_string<C,Tr,A> Replace (continued) (§iso.21.4.6.6)

All operations return the string to which they are applied.

```cpp
s.replace(b,e,x)
```

Replace [b:e) with x; x is a string, a C-style string, or an initializer_list<char_type>.

```cpp
s.replace(b,e,p,n)
```

Replace [b:e) with [p:p+n).

```cpp
s.replace(b,e,n,c)
```

Replace [b:e) with n copies of the character c.

```cpp
s.replace(b,e,b2,e2)
```

Replace [b:e) with [b2:e2).

The replace() replaces one substring with another and adjusts the string’s size accordingly. For example:

```cpp
void f()
{
    string s = "but I have heard it works even if you don't believe in it";
    s.replace(0,4,""); // erase initial " but "
    s.replace(s.find("even"),4,"only");
    s.replace(s.find(" don't"),6,"");
    // erase by replacing with ""
    assert(s=="I have heard it works only if you believe in it");
}
```

Code relying on “magic” constants like the number of characters to be replaced is error-prone.

A replace() returns a reference to the object for which it was called. This can be used for chaining operations:

```cpp
void f2()
{
    string s = "but I have heard it works even if you don't believe in it";
    s.replace(0,4,"").replace(s.find("even"),4,"only").replace(s.find(" don't"),6,"");
    assert(s=="I have heard it works only if you believe in it");
}
```

### 36.3.7 The find Family

There is a bewildering variety of functions for finding substrings. As usual, find() searches from s.begin() onward, whereas rfind() searches backward from s.end().

The find functions use string::npos (“not a position”) to represent “not found.”

### basic_string<C,Tr,A> Find Element (§iso.21.4.7.2)

x can be a character, a string, or a C-style string. All operations are noexcept.

| Operation | Description |
|---|---|
| `pos=s.find(x)` | Find x in s; pos is the index of the first character found or string::npos. |
| `pos=s.find(x,pos2)` | Find x in s[pos2:s.size()); pos is the index of the first character found or string::npos. |
| `pos=s.find(basic_string(s,pos2),pos2)` | Find x in s[pos2:s.size()); pos is the index of the first character found or string::npos. |
| `pos=s.find(p,pos2,n)` | Find x in s[pos2:s.size()); pos is the index of the first character found or string::npos. |
| `pos=s.find(basic_string{p,n},pos2)` | Find x in s[pos2:s.size()); pos is the index of the first character found or string::npos. |
| `pos=s.rfind(x,pos2)` | Find x in s[0:pos2); pos is the position of the first character of x closest to the end of s or string::npos. |
| `pos=s.rfind(x)` | Find x in s; pos is the position of the first character of x closest to the end of s or string::npos. |
| `pos=s.rfind(p,string::npos)` | Find x in s; pos is the position of the first character of x closest to the end of s or string::npos. |
| `pos=s.rfind(p,pos2,n)` | Find x in s[0:pos2); pos is the position of the first character of x closest to the end of s or string::npos. |
| `pos=s.rfind(basic_string{p,n},pos2)` | Find x in s[0:pos2); pos is the position of the first character of x closest to the end of s or string::npos. |

For example:

```cpp
void f()
{
    string s {"accdcde"};
    auto i1 = s.find("cd");
    // i1==2 s[2]=='c' && s[3]=='d'
    auto i2 = s.rfind("cd");
    // i2==4 s[4]=='c' && s[5]=='d'
}
```

The find_*_of() functions differ from find() and rfind() by looking for a single character, rather than a whole sequence of characters:

### basic_string<C,Tr,A> Find Elements from a Set (§iso.21.4.7.4)

x can be a character, a string, or a C-style string; p is a C-style string. All operations are noexcept.

| Operation | Description |
|---|---|
| `pos2=s.find_first_of(x,pos)` | Find a character from x in s[pos:s.size()); pos2 is the position of the first character from x in s[pos:s.size()) or string::npos. |
| `pos=s.find_first_of(x)` | Find a character from x in s; pos is the position of the first character from x or string::npos. |
| `pos=s.find_first_of(s2,0)` | Find a character from s2 in s; pos is the position of the first character from s2 or string::npos. |
| `pos2=s.find_first_of(p,pos,n)` | Find a character from p in s[pos:pos+n); pos2 is the position of the first character from p or string::npos. |
| `pos2=s.find_first_of(basic_string{p,n},pos)` | Find a character from basic_string{p,n} in s[pos:s.size()); pos2 is the position of the first character from basic_string{p,n} or string::npos. |
| `pos2=s.find_last_of(x,pos)` | Find a character from x in s[0:pos); pos2 is the position of the character from x closest to the end of s or string::npos. |
| `pos=s.find_last_of(x)` | Find a character from x in s; pos is the position of the character from x closest to the end of s or string::npos. |
| `pos=s.find_last_of(s2,0)` | Find a character from s2 in s; pos is the position of the character from s2 closest to the end of s or string::npos. |
| `pos2=s.find_last_of(p,pos,n)` | Find a character from p in s[0:pos); pos2 is the position of the character from p closest to the end of s or string::npos. |
| `pos2=s.find_last_of(basic_string{p,n},pos)` | Find a character from basic_string{p,n} in s[0:pos); pos2 is the position of the character from basic_string{p,n} closest to the end of s or string::npos. |
| `pos2=s.find_first_not_of(x,pos)` | Find a character not from x in s[pos:s.size()); pos2 is the position of the first character not from x in s[pos:s.size()) or string::npos. |
| `pos=s.find_first_not_of(x)` | Find a character not from x in s; pos is the position of the first character not from x or string::npos. |
| `pos=s.find_first_not_of(s2,0)` | Find a character not from s2 in s; pos is the position of the first character not from s2 or string::npos. |
| `pos2=s.find_first_not_of(p,pos,n)` | Find a character not from p in s[pos:pos+n); pos2 is the position of the first character not from p or string::npos. |
| `pos2=s.find_first_not_of(basic_string{p,n},pos)` | Find a character not from basic_string{p,n} in s[pos:s.size()); pos2 is the position of the first character not from basic_string{p,n} or string::npos. |
| `pos2=s.find_last_not_of(x,pos)` | Find a character not from x in s[0:pos); pos2 is the position of the character not from x closest to the end of s or string::npos. |
| `pos=s.find_last_not_of(x)` | Find a character not from x in s; pos is the position of the character not from x closest to the end of s or string::npos. |
| `pos=s.find_last_not_of(s2,0)` | Find a character not from s2 in s; pos is the position of the character not from s2 closest to the end of s or string::npos. |
| `pos2=s.find_last_not_of(p,pos,n)` | Find a character not from p in s[0:pos); pos2 is the position of the character not from p closest to the end of s or string::npos. |
| `pos2=s.find_last_not_of(basic_string{p,n},pos)` | Find a character not from basic_string{p,n} in s[0:pos); pos2 is the position of the character not from basic_string{p,n} closest to the end of s or string::npos. |

For example:

```cpp
string s {"accdcde"};
auto i1 = s.find("cd");
// i1==2 s[2]=='c' && s[3]=='d'
auto i2 = s.rfind("cd");
// i2==4 s[4]=='c' && s[5]=='d'
auto i3 = s.find_first_of("cd"); // i3==1 s[1]=='c'
auto i4 = s.find_last_of("cd");
// i4==5 s[5]=='d'
auto i5 = s.find_first_not_of("cd"); // i5==0 s[0]=='c' && s[0]!='d'
auto i6 = s.find_last_not_of("cd");
// i6==6 s[6]!='c' && s[6]!='d'
```

### 36.3.8 Substrings

A basic_string offers a low-level notion of substring:

### basic_string<C,Tr,A> Substrings (§iso.21.4.7.8)

| Operation | Description |
|---|---|
| `s2=s.substr(pos,n)` | s2 is a string of n characters from s[pos:pos+n); if pos+n>s.size(), m=min(s.size()-pos,n). |
| `s2=basic_string(&s[pos],m)` | where m=min(s.size()-pos,n). |
| `s2=s.substr(pos)` | s2 is a string from s[pos:s.size()). |
| `s2=s.substr(pos,string::npos)` | s2 is a string from s[pos:s.size()). |
| `s2=s.substr(0)` | s2 is a string from s[0:s.size()). |
| `s2=s.substr(0,string::npos)` | s2 is a string from s[0:s.size()). |

Note that substr() creates a new string:

```cpp
void user()
{
    string s = "Mary had a little lamb";
    string s2 = s.substr(0,4);
    // s2 == "Mary"
    s2 = "Rose";
    // does not change s
}
```

We can compare substrings:

### basic_string<C,Tr,A> Compare (§iso.21.4.7.9)

| Operation | Description |
|---|---|
| `n=s.compare(s2)` | A lexicographical comparison of s and s2; using char_traits<C>::compare() for comparison; n=0 if s==s2; n<0 if s<s2; n>0 if s>s2; noexcept. |
| `n2=s.compare(pos,n,s2)` | n2=basic_string{s,pos,n}.compare(s2). |
| `n2=s.compare(pos,n,s2,pos2,n2)` | n2=basic_string{s,pos,n}.compare(basic_string{s2,pos2,n2}). |
| `n=s.compare(p)` | n=s.compare(basic_string{p}); p is a C-style string. |
| `n2=s.compare(pos,n,p)` | n2=basic_string{s,pos,n}.compare(basic_string{p}); p is a C-style string. |
| `n2=s.compare(pos,n,p,n2)` | n2=basic_string{s,pos,n}.compare(basic_string{p,n2}); p is a C-style string. |

For example:

```cpp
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

### 36.4 Advice

- [1] Use character classifications rather than handcrafted checks on character ranges; §36.2.1.
- [2] If you implement string-like abstractions, use character_traits to implement operations on characters; §36.2.2.
- [3] A basic_string can be used to make strings of characters on any type; §36.3.
- [4] Use strings as variables and members rather than as base classes; §36.3.
- [5] Prefer string operations to C-style string functions; §36.3.1.
- [6] Return strings by value (rely on move semantics); §36.3.2.
- [7] Use string::npos to indicate “the rest of the string”; §36.3.2.
- [8] Do not pass a nullptr to a string function expecting a C-style string; §36.3.2.
- [9] A string can grow and shrink, as needed; §36.3.3.
- [10] Use at() rather than iterators or [] when you want range checking; §36.3.3, §36.3.6.
- [11] Use iterators and [] rather than at() when you want to optimize speed; §36.3.3, §36.3.6.
- [12] If you use strings, catch length_error and out_of_range somewhere; §36.3.3.
- [13] Use c_str() to produce a C-style string representation of a string (only) when you have to; §36.3.3.
- [14] string input is type sensitive and doesn’t overflow; §36.3.4.
- [15] Prefer a string_stream or a generic value extraction function (such as to<X>) over direct use of str* numeric conversion functions; §36.3.5.
- [16] Use the find() operations to locate values in a string (rather than writing an explicit loop); §36.3.7.
- [17] Directly or indirectly, use substr() to read substrings and replace() to write substrings; §36.3.8.

## Regular Expressions

> _If the code and the comments disagree,_
> _then both are probably wrong._
>
> _– Norm Schryer_

- Regular Expressions
- Regular Expression Notation
