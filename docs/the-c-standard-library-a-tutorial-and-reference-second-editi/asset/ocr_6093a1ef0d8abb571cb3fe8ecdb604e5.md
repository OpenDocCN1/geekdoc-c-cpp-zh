```
typedef typename iterator_traits<ForwardIter>::value_type VT;
ForwardIter save(beg);
try {
    for (; num--; ++beg)
        ::new (static_cast<void*>(&(*beg)))VT(value);
}
return beg;
catch (...) {
    for (; save!=beg; ++save) {
        save->~VT();
    }
    throw;
}
}
```

+   • See Section 19.3, page 1028, for an example of the use of uninitialized_fill_n().

+   • Before C++11, the return type was void.

```
ForwardIterator uninitialized_copy (InputIterator sourceBeg,
                                    InputIterator sourceEnd,
                                    ForwardIterator destBeg)
```

+   • Initializes the memory starting at destBeg with the elements in the range [sourceBeg,sourceEnd).
+   • Returns the position after the last initialized element.
+   • The function either succeeds or has no effect.
+   • The function usually is implemented as follows:

```
namespace std {
template <typename InputIter, typename ForwIter>
ForwIter uninitialized_copy(InputIter pos, InputIter end,
                            ForwIter dest)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(dest);
    try {
        for (; pos!=end; ++pos,++dest)
            ::new (static_cast<void*>(&(*dest)))VT(*pos);
    }
    return dest;
    catch (...) {
        for (; save!=dest; ++save)
            save->~VT();
    }
}
```