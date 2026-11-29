A reference to the Nth element of the pair p; N must be 0 or 1

The make_pair function avoids explicit mention of the element types of a pair. For example: auto p = make_pair("Harvard",1736);

# 34.2.4.2 tuple

In <tuple>, the standard library provides class tuple and various supporting facilities. A tuple is a ptg10564057 sequence of N elements of arbitrary types:

```
template<typename... Types>
class tuple {
public:
// ...
};
```

The number of elements is zero or positive.

For details of tuple design, implementation, and use, see §28.5 and §28.6.4.

# tuple<Types...> Members (§iso.20.4.2) (continues)

```
tuple t {};
```

Default constructor: the empty tuple; constexpr

```
tuple t {args};
```

t has one element for each element of args; explicit

```
tuple t {t2};
```

Construct from tuple t2