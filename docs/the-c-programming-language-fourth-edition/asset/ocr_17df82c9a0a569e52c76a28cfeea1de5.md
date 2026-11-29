A resize() or reserve() that would cause size() to exceed max_size() will throw std::length_error.

# Section 36.3.3

# Fundamental Operations

1041

An example:

```
void fill(istream& in, string& s, int max)
// use s as target for low-level input (simplified)
{
s.reserve(max);
// make sure there is enough allocated space
in.read(&s[0],max);
const int n = in.gcount();
// number of characters read
s.resize(n);
s.shrink_to_fit(); // discard excess capacity
}
```

Here, I “forget” to make use of the number of characters read. That’s sloppy.

# basic_string<C,Tr,A> Access (§iso.21.4.5)

```
s[i]
```