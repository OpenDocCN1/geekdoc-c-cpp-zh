```
pair(); // default constructor
pair(const T1& x, const T2& y);

// copy operations:
template<class U, class V> pair(const pair<U, V>& p);
};

template <class T1, class T2>
pair<T1,T2> make_pair(T1 x, T2 y) { return pair<T1,T2>(x,y); }
```

The make_pair function makes the use of pairs simple. For example, here is the outline of a function that returns a value and an error indicator:

```
pair<double,error_indicator> my_fct(double d)
{
    errno = 0; // clear C-style global error indicator
    // do a lot of computation involving computing x
    error_indicator ee = errno;
    errno = 0; // clear C-style global error indicator
    return make_pair(x,ee);
}
```

This example of a useful idiom can be used like this:

```
pair<int,error_indicator> res = my_fct(123.456);
if (res.second==0) {
    // use res.first
}
else {
    // oops: error
}
```

# B.7 I/O streams

The I/O stream library provides formatted and unformatted buffered I/O of text and numeric values. The definitions for I/O stream facilities are found in <iostream>, <ostream>, etc.; see §B.11.1.
An ostream converts typed objects to a stream of characters (bytes):