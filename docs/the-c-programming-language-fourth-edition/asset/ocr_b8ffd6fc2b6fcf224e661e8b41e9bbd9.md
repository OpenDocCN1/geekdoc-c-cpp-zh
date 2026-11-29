```
// print (##12) (12)
```

# istream Manipulators (§iso.27.5.6, §iso.27.7.4)

+   s>>skipws

Skip whitespace (in <ios> )

+   s>>noskipws s.unsetf(ios_base::skipws) (in <ios> ) ptg10564057

+   is>>ws

Eat whitespace (in <istream> )

By default >> skips whitespace (§38.4.1). This default can be modified by >>skipws and >>noskipws. For example:

```
string input {"0 1 2 3 4"};
istringstream iss {input};
string s;
for (char ch; iss>>ch;)
s += ch;
cout << s;
// print "01234"
istringstream iss2 {input};
iss>>noskipws;
for (char ch; iss2>>ch;)
s += ch;
```