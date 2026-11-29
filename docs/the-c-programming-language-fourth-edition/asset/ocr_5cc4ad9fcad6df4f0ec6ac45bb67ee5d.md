```
E* elem;
ptg10564057
};
template<class E>
Vector::Vector(std::initializer_list<E> s)
:sz{s.size()}
// set vector size
{
reserve(sz);
// get the right amount of space
uninitialized_copy(s.begin(), s.end(), elem);
// initialize elements in elem[0:s.size()])
}
```

The initializer lists are part of the universal and uniform initialization design (§17.3).

# 17.3.4.3 Direct and Copy Initialization

The distinction between direct initialization and copy initialization (§16.2.6) is maintained for {}

initialization. For a container, this implies that the distinction is applied to both the container and its elements:

Section 17.3.4.3