Algorithms that search for something in a sequence usually return the end of the sequence to indicate “not found”; for example:

```
auto p = find(v.begin(),v.end(),x); // look for x in v
if (p!=v.end()) {
// x found at p
}
else {
// x not found in [v.begin():v.end())
}
```

# Section 33.1.1

# Iterator Model

955

Algorithms that write to a sequence often are given only an iterator to its first element. In that case, it is the programmer's responsibility not to write beyond the end of that sequence. For example: template<typename Iter>

```
void forward(Iter p, int n)
{
while (n>0)
*p++ = --n;
}
void user()
```