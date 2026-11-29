```
public:
typedef T value_type;

void operator= (const T&);
void operator= (const valarray<T>&) const;
void operator*= (const valarray<T>&) const;
void operator/= (const valarray<T>&) const;
void operator%= (const valarray<T>&) const;
void operator+= (const valarray<T>&) const;
void operator-= (const valarray<T>&) const;
void operator&= (const valarray<T>&) const;
void operator|= (const valarray<T>&) const;
void operator^= (const valarray<T>&) const;
void operator<<= (const valarray<T>&) const;
void operator>>= (const valarray<T>&) const;
~gslice_array()};
private:
gslice_array();
gslice_array(const gslice_array<T>&);
gslice_array& operator=(const gslice_array<T>&);
...;
};
}
```

As with slice_array, note that class gslice_array> is intended purely as an internal helper class for gslices and should be transparent to the user. Thus, all constructors and the assignment operator of class gslice_array> are private.

# Class mask_array

Objects of class mask_array are created by using a valarray<bool> as the index of a nonconstant valarray:

```
namespace std {
template <typename T>
class valarray {
public:
mask_array<T> operator[] (const valarray<bool>&);
...;
};
};
```

The class mask_array provides the following operations:

```
namespace std {
```