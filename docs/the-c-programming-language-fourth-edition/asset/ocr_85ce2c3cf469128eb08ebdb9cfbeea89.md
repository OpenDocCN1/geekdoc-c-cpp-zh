```
s.replace(pos,n,p,n2)
```

Replace s[pos:pos+n) with [p:p+n2);

s2 is a string or a C-style string

```
s=s.replace(pos,n,s2)
```

Replace s[pos:pos+n) with s2;

s2 is a string or a C-style string

```
s.replace(pos,n,n2,c)
```

Replace s[pos:pos+n) with n2 copies of the character c

# basic_string<C,Tr,A> Replace (continued) (§iso.21.4.6.6)

All operations return the string to which they are applied

```
s.replace(b,e,x)
```

Replace [b:e) with x; x is a string, a C-style string, or an initializer_list<char_type>

```
s.replace(b,e,p,n)
```

Replace [b:e) with [p:p+n)

```
s.replace(b,e,n,c)
```

Replace [b:e) with n copies of the character c

```
s.replace(b,e,b2,e2)
```