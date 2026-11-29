```
valarray<char> v0 {"abcdefghijklmnop", 16};
valarray<char> v1 {"ABC",3};
const bool vb[] {false, false , true , true , false , true};
v0[valarray<bool>(vb,6)] = v1;
// v0=={"abABcGhijklmnop",16}
•
```

A valarray<size_t e_t> (a set of indices) of a const valarray: valarray<T> operator[](const valarray<size_t e_t>&) const; // references to elements
// ...

```
const valarray<char> v0 {"abcdefghijklmnop",16};
const size_t vi[] {7, 5, 2, 3, 8};
valarray<char> v1 {v0[valarray<size_t e_t>(vi,5)]};
// v1=={"hfcdi",5}
•
```

A valarray<size_t e_t> (a set of indices) of a non-const valarray:
ptg10564057
indirect_array<T> operator[](const valarray<size_t e_t>&); // references to elements
// ...

```
valarray<char> v0 {"abcdefghijklmnop",16};
valarray<char> v1 {"ABCDE",5};
```