```
};
```

```
template <class T> struct logical_and {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};
```

```
template <class T> struct logical_or {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};
```

```
template <class T> struct logical_not {
    using argument_type = T;
    using result_type = bool;
};
```

```
template <class T> struct bit_and {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};
```

```
template <class T> struct bit_or {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};
```

```
template <class T> struct bit_xor {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};
```

```
template <class T> struct bit_not {
    using argument_type = T;
    using result_type = T;
};
```

```
template<class R, class T1>
class function<R(T1)> {
public:
    using argument_type = T1;
};
```

```
template<class R, class T1, class T2>
class function<R(T1, T2)> {
public:
    using first_argument_type = T1;
    using second_argument_type = T2;
};
```