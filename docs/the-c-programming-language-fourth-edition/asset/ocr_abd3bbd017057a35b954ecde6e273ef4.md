```
size_t curr; // index of current element
```

```
T& ref(size_t i) const { return (*v)[s.start()+i*s.stride()]; }
```

```
public:
```

```
Slice_iter(valarray<T> * vv, slice ss, size_t pos =0)
```

```
ptg10564057
```

```
:v{vv}, s{ss}, curr{0} {}
```