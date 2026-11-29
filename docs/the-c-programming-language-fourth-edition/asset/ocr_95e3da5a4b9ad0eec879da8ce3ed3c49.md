```
};
```

Assume that a **Representation** can be huge and that a `write_block()` is expensive compared to testing a `bool`. Then, depending on the use of **Images**, it can make sense to implement the copy constructor as a shallow copy:

```
Image::Image(const Image& a)
// do shallow copy and prepare for copy-on-wr ite
:rep{a.rep},
shared{true}
{
}
```

We protect the argument to that copy constructor by copying the **Representation** before a write:

# Section 17.5.1.3

# The Meaning of Copy

```
void write_block(Descriptor d)
{
if (shared) {
rep =clone();
// make a copy of *rep
shared = false;
```