For example:

```
void add_middle(string& s, const string& middle)
// add middle name
{
auto p = s.find(' ');
s.insert(p, ' '+middle);
}
```

```
void test()
{
string dmr = "Dennis Ritchie";
add_middle(dmr,"MacAlistair");
ptg10564057
cout << dmr << "\n";
}
```

As for vectors, append()ing (adding characters at the end) is typically more efficient than insert()ing elsewhere.

In the following, I use s[b:e) to denote a sequence of elements [b:e) in s:

basic_string<C,Tr,A> Replace (§iso.21.4.6.6) (continues)

All operations return the string to which they are applied

```
s.replace(pos,n,s2,pos2,n2)
```

Replace s[pos:pos+n) with s2[pos2:pos2+n2)