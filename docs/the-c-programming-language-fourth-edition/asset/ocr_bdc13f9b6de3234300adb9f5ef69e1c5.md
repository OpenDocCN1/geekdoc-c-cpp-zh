Note: unique_ptr does not offer a copy constructor or copy assignment.
Had it done so, the meaning of “ownership” would have been very hard to
define and/or use. If you feel the need for copies, consider using a
shared_ptr (§34.3.2).

It is possible to have a unique_ptr for a built-in array. For example:
unique_ptr<int[]> make_sequence(int n)

```
{
unique_ptr p {new int[n]};
for (int i=0; i<n; ++i)
p[i]=i;
return p;
}
```

This is provided as a specialization:

# Section 34.3.1

# unique_ptr

989

```
template<typename T, typename D>
class unique_ptr<T[],D> {
// specialization for arrays (§iso.20.7.1.3)
// the default D=default_delete<T> comes from the general unique_ptr
public:
//
```