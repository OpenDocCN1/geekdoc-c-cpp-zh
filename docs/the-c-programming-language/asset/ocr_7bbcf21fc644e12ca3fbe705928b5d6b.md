# ## Section 36.3.7 The find Family

For example:

```
```
void f()
{
    string s ("accddde");

    auto i1 = s.find("cd");   // i1==2   s[2]=='c' && s[3]=='d'
    auto i2 = s.rfind("cd");  // i2==4   s[4]=='c' && s[5]=='d'
}
```
```

The `find _ of()` functions differ from `find()` and `rfind()` by looking for a single character, rather than a whole sequence of characters:

| `basic_string<C,Tr,Al>` Find Elements from a Set ($10.21.4.7.4$) |  |
| :--- | :--- |
| `x` can be a character, a `string`, or a C-style `string`; `p` is a C-style `string`. All operations are noexcept. |  |

| `pos2=s.find_first_of(x,pos)` | Find a character from **x** in **s[pos.s.size()**]; |
| :--- | :--- |
| `pos2` is the position of the first character from **x** in **s[pos.s.size()**] or **string::npos** |
| `pos=s.find_first_of(x)` | `pos=s.find_first_of(s2,0)` |
| `pos2=s.find_first_of(p,pos,n)` | `pos2=s.find_first_of(pos,basic_string(p,n))` |
| `pos2=s.find_last_of(x,pos)` | Find a character from **x** in **s[0:pos]**; |
| :--- | :--- |
| `pos2` is the position of the character from **x** closest to the end of **s** or **string::npos** | |
| `pos=s.find_last_of(x)` | `pos=s.find_first_of(s2,0)` |
| `pos2=s.find_last_of(p,pos,n)` | `pos2=s.find_first_of(pos,basic_string(p,n))` |
| `pos2=s.find_first_not_of(x,pos)` | Find a character not from **x** in **s[pos.s.size()**]; |
| :--- | :--- |
| `pos2` is the position of the first character from **x** not in **s[pos.s.size()**] or **string::npos** | |
| `pos=s.find_first_not_of(x)` | `pos=s.find_first_not_of(s2,0)` |
| `pos2=s.find_first_not_of(p,pos,n)` | `pos2=s.find_first_not_of(pos,basic_string(p,n))` |
| `pos2=s.find_last_not_of(x,pos)` | Find a character not from **x** in **s[0:pos]**; |
| :--- | :--- |
| `pos` is the position of the character from **x** closest to the end of **s** or **string::npos** | |
| `pos=s.find_last_not_of(x)` | `pos=s.find_first_not_of(s2,0)` |
| `pos2=s.find_last_not_of(p,pos,n)` | `pos2=s.find_first_not_of(pos,basic_string(p,n))` |

For example:

```
```
string s ("accddde");

auto i1 = s.find("cd");     // i1==2  s[2]=='c' && s[3]=='d'
auto i2 = s.rfind("cd");    // i2==4  s[4]=='c' && s[5]=='d'

auto i3 = s.find_first_of("cd");    // i3==1  s[1]=='c'
auto i4 = s.find_last_of("cd");     // i4==5  s[5]=='d'
auto i5 = s.find_first_not_of("cd");// i5==0  s[0]=='a' && s[0]!='d'
auto i6 = s.find_last_not_of("cd"); // i6==6  s[6]=='e' && s[6]!='d'
```
```