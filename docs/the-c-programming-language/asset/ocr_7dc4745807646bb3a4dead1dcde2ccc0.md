To explicitly use an `initializer_list` you must `#include` the header file in which it is defined: `<initializer_list>`. However, since `vector`, `map`, etc., use `initializer_list`s, their headers (`<vector>`, `<map>`, etc.) already `#include<initializer_list>`, so you rarely have to do so directly.

The elements of an `initializer_list` are immutable. Don’t even think about trying to modify their values. For example:

```
    int f(std::initializer_list<int> x, int val)
    {
        *x.begin() = val;        // error: attempt to change the value of an initializer-list element
        return *x.begin();       // OK
    }

    void g()
    {
        for (int i=0; i!=10; ++i)
            cout << f({1,2,3},i) << '\n';
    }
```

Had the assignment in `f()` succeeded, it would have appeared that the value of `1` (in `{1,2,3}`) could change. That would have done serious damage to some of our most fundamental concepts. Because `initializer_list` elements are immutable, we cannot apply a move constructor (§3.3.2, §17.5.2) to them.

A container might implement an initializer-list constructor like this:

```
    template<class E>
    class Vector {
    public:
        Vector(std::initializer_list<E> s); // initializer-list constructor
        // ...
    private:
        int sz;
        E* elem;
    };

    template<class E>
    Vector::Vector(std::initializer_list<E> s)
        :sz(s.size())                  // set vector size
    {
        reserve(sz);                   // get the right amount of space
        uninitialized_copy(s.begin(), s.end(), elem); // initialize elements in elem[0:s.size())
    }
```

The initializer lists are part of the universal and uniform initialization design (§17.3).

# 17.3.4.3 Direct and Copy Initialization

The distinction between direct initialization and copy initialization (§16.2.6) is maintained for `{}` initialization. For a container, this implies that the distinction is applied to both the container and its elements: