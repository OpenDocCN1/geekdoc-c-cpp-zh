For example:

```
void f()
{
    string s ("accdcde");
    auto i1 = s.find("cd");     // i1==2   s[2]=='c' && s[3]=='d'
    auto i2 = s.rfind("cd");    // i2==4   s[4]=='c' && s[5]=='d'
}
```

The find_*_of() functions differ from find() and rfind() by looking for a single character, rather than a whole sequence of characters:

| basic_string<charT,Traits,All> Find Elements from a Set (§iso.21.4.7.4) |
|---|
| x can be a character, a string, or a C-style string; p is a C-style string. All operations are noexcept. |
| pos2=s.find_first_of(x,pos) | Find a character from x in s[pos..size()); pos2 is the position of the first character from x in s[pos..size()) or string::npos |
| pos=s.find_first_of(x) | pos=s.find_first_of(x,0) |
| pos2=s.find_first_of(p,pos,n) | pos2=s.find_first_of(pos,basic_string(p,n)) |
| pos2=s.find_last_of(x,pos) | Find a character from x in s[0..pos); pos2 is the position of the character from x closest to the end of s or string::npos |
| pos=s.find_last_of(x) | pos=s.find_last_of(x,0) |
| pos2=s.find_last_of(p,pos,n) | pos2=s.find_last_of(pos,basic_string(p,n)) |
| pos2=s.find_first_not_of(x,pos) | Find a character not from x in s[pos..size()); pos2 is the position of the first character from x not in s[pos..size()) or string::npos |
| pos=s.find_first_not_of(x) | pos=s.find_first_not_of(x,0) |
| pos2=s.find_first_not_of(p,pos,n) | pos2=s.find_first_not_of(pos,basic_string(p,n)) |
| pos2=s.find_last_not_of(x,pos) | Find a character not from x in s[0..pos); pos is the position of the character not from x closest to the end of s or string::npos |
| pos=s.find_last_not_of(x) | pos=s.find_first_not_of(x,0) |
| pos=s.find_last_not_of(p,pos,n) | pos=s.find_last_not_of(pos,basic_string(p,n)) |

For example:

```
string s ("accdcde");
auto i1 = s.find("cd");     // i1==2   s[2]=='c' && s[3]=='d'
auto i2 = s.rfind("cd");    // i2==4   s[4]=='c' && s[5]=='d'

auto i3 = s.find_first_of("cd");   // i3==1   s[1]=='c'
auto i4 = s.find_last_of("cd");    // i4==5   s[5]=='d'
auto i5 = s.find_first_not_of("cd"); // i5==0   s[0]=='a' && s[6]=='e'
auto i6 = s.find_last_not_of("cd");  // i6==6   s[6]=='c' && s[6]=='d'
```