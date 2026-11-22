```
a = rotate_left(a + H(b,c,d) + x + ac, s) + b;
}
```

```
inline void MD5::II(uint4 &a, uint4 b, uint4 c,
uint4 d, uint4 x, uint4 s, uint4 ac) {
a = rotate_left(a + I(b,c,d) + x + ac, s) + b;
}
```

```
//default constructor, just initailize
MDS::MDS()
{
init();
}
```

```
//nifty shortcut ctor, compute MD5 for string and
finalize it right away
MDS::MDS(const string &text)
{
init();
update(text.c_str(), text.length());
finalize();
}
```

```
void MD5::init()
{
finalized = false;
}
```

```
count[0] = 0;
count[1] = 0;
```

```
//load magic initialization constants.
state[0] = 0x67452301,
state[1] = 0xefcdab89,
state[2] = 0x98badcfe,
state[3] = 0x10325476;
}
```

```
//decodes input (unsigned char) into output (uint4).
Assumes len is a multiple of 4.
void MD5::decode(uint4 output[], const uint1 input[],
size_typelen)
{
for (unsigned inti = 0, j = 0; j < len; i++, j += 4)
output[i] = ((uint4) input[j]) | (((uint4) input[j+1])
<< 8) |
```