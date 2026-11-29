

| Operation | Description |
|---|---|
| `bs<<=n` | 逻辑左移（用0填充） |
| `bs>>=n` | 逻辑右移（用0填充） |
| `bs.set()` | 将`bs`的每一位设置为1 |
| `bs.set(i,v)` | `bs[i]=v` |
| `bs.reset()` | 将`bs`的每一位设置为0 |
| `bs.reset(i)` | `bs[i]=0` |
| `bs.flip()` | 对`bs`中的每一位执行`bs[i]=!bs[i]` |
| `bs.flip(i)` | `bs[i]=!bs[i]` |
| `bs2=~bs` | 构造补集：`bs2=bs, bs2.flip()` |
| `bs2=bs<<n` | 构造左移集：`bs2=bs, bs2<<=n` |
| `bs2=bs>>n` | 构造右移集：`bs2=bs, bs2>>=n` |
| `bs3=bs&bs2` | 按位与：对`bs`中的每一位执行`bs3[i]=bs[i]&bs2[i]` |
| `bs3=bs|bs2` | 按位或：对`bs`中的每一位执行`bs3[i]=bs[i]|bs2[i]` |
| `bs3=bs^bs2` | 按位异或：对`bs`中的每一位执行`bs3[i]=bs[i]^bs2[i]` |
| `is>>bs` | 从`is`读入`bs`；`is`是一个`istream` |
| `os<<bs` | 将`bs`写入`os`；`os`是一个`ostream` |

The `>>` and `<<` are I/O operators when their first operand is an iostream; otherwise, they are shift operators and their second operand must be an integer. For example:

```
bitset<> bs ("10010111");
cout << bs << '\n'; // write "10010111" to cout
auto bs2 = bs<<3; // bs2 == "01111000";
cout << bs2 << '\n'; // write "00111000" to cout
cin >> bs; // read from cin
bs2 = bs>>3; // bs2 == "00011001" if the input was "11001111"
cout << bs2 << '\n'; // write "00011001" to cout
```

When bits are shifted, a logical (rather than cyclic) shift is used. That implies that some bits “fall off the end” and that some positions get the default value 0. Note that because `size_t` is an unsigned type, it is not possible to shift by a negative number. It does, however, imply that `bs<<-1` shifts by a very large positive value, thus leaving every bit of the bitset `bs` with the value 0. Your compiler should warn against this.

A bitset also supports common operations such as `size()`, `==`, I/O, etc.:

| Operation | Description |
|---|---|
| `n=bs.to_ulong()` | `n` is the unsigned long corresponding to `bs` |
| `n=bs.to_ullong()` | `n` is the unsigned long long corresponding to `bs` |
| `s=bs.to_string<C,Tr,A>(c0,c1)` | `s[i]=bs[i]?c1:c0`; `s` is a basic_string<C,Tr,A> |
| `s=bs.to_string<C,Tr,A>(c0)` | `s=bs.template to_string<C,Tr,A>(c0,C('1'))` |
| `s=bs.to_string<C,Tr,A>()` | `s=bs.template to_string<C,Tr,A>(C('0'),C('1'))` |
| `n=bs.count()` | `n` is the number of bits with value 1 in `bs` |
| `n=bs.size()` | `n` is the number of bits in `bs` |
| `bs==bs2` | Do `bs` and `bs2` have the same value? |
| `bs!=bs2` | `!(bs==bs2)` |
| `bs.all()` | Do all bits in `bs` have the value 1? |
| `bs.any()` | Does any bit in `bs` have the value 1? |
| `bs.none()` | Does no bit in `bs` have the value 1? |
| `hash<bitset<N>>` | Specialization of `hash` for `bitset<N>` |

The operations `to_ulong()` and `to_string()` provide the inverse operations to the constructors. To avoid nonobvious conversions, named operations were preferred over conversion operators. If the value of the bitset has so many significant bits that it cannot be represented as an unsigned long, `to_ulong()` throws `overflow_error`; so does `to_ullong()` if its bitset argument doesn't fit.

Fortunately, the template arguments for the `basic_string` returned by `to_string` are defaulted. For example, we could write out the binary representation of an int:

```
void binary(int i)
{
    bitset<8*sizeof(int)> b = i;         // assume 8-bit byte (see also §40.2)
    cout << b.to_string<char,char_traits<char>,allocator<char> >() << '\n'; // general and verbose
    cout << b.to_string<char>() << '\n';   // use default traits and allocator
    cout << b.to_string() << '\n';         // use all defaults
    cout << b.to_string() << '\n';         // use all defaults
}
```

This prints the bits represented as 1s and 0s from left to right, with the most significant bit leftmost, so that argument 123 would give the output

```
00000000000000000000000001111011
00000000000000000000000001111011
00000000000000000000000001111011
00000000000000000000000001111011
```

For this example, it is simpler to directly use the bitset output operator:

```
void binary2(int i)
{
    bitset<8*sizeof(int)> b = i;         // assume 8-bit byte (see also §40.2)
    cout << b << '\n';
}
```

## 34.2.3 vector<bool>

The `vector<bool>` from `<vector>` is a specialization of `vector` (§31.4) providing compact storage of bits (bools):

```
template<typename A>
class vector<bool,A> { // specialization of vector<T,A> (§31.4)
public:
    using const_reference = bool;
    using value_type = bool;
    // like vector<T,A>

    class reference { // support zero-based subscripting in [0:v.size())
        friend class vector;
        reference() noexcept;
    public:
        ~reference();
        operator bool() const noexcept;
        reference& operator=(const bool x) noexcept; // v[i] = x
        reference& operator=(const reference& x) noexcept; // v[i] = v[j]
        void flip() noexcept; // flip the bit: v[i]=!v[i]
    };

    void flip() noexcept; // flip all bits of v

    // ...
};
```

The similarity to `bitset` is obvious, but, unlike `bitset` but like `vector<T>`, `vector<bool>` has an allocator and can have its size changed.

As in a `vector<T>`, elements of a `vector<bool>` with higher indices have higher addresses:

| position: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|-----------|---|---|---|---|---|---|---|---|---|---|
| `vector<bool>`: | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |

This is exactly the opposite of the layout in a `bitset`. Also, there is no direct support for converting integers and strings to and from a `vector<bool>`.

Use `vector<bool>` as you would any other `vector<T>`, but expect operations on a single bit to be less efficient than the equivalent operations on a `vector<char>`. Also, it is impossible in C++ to completely faithfully mimic the behavior of a (built-in) reference with a proxy, so don't try to be subtle about value/value distinctions when using a `vector<bool>`.

## 34.2.4 Tuples

The standard library provides two ways of grouping values of arbitrary types into a single object:

- A `pair` (§34.2.4.1) holds two values.
- A `tuple` (§34.2.4.2) holds zero or more values.

We use `pair` when it is useful to know (statically) that we have exactly two values. With `tuple`, we always have to deal with all possible numbers of values.

### 34.2.4.1 pair

In `<utility>`, the standard library provides class `pair` for manipulating pairs of values:

```
template<typename T, typename U>
struct pair {
    using first_type = T; // the type of the first element
    using second_type = U; // the type of the second element

    T first; // first element
    U second; // second element

    // ...
};
```

| | `pair<T,U>` (§iso.20.3.2) |
|---|---|
| `pair p {}` | Default constructor: `pair p {T{},U{}}`; constexpr |
| `pair p (x,y)` | `p.first` is initialized to `x` and `p.second` is initialized to `y` |
| `pair p (p2)` | Construct from the pair `p2`: `pair p {p2.first,p2.second}` |
| `pair p (piecewise_construct,t1,t2)` | `p.first` is constructed from the elements of tuple `t1`, and `p.second` is constructed from the elements of tuple `t2` |
| `~pair()` | Destructor: destroy `p.first` and `p.second` |
| `p2=p` | Copy assignment: `p2.first=p.first` and `p2.second=p.second` |
| `p2=move(p)` | Move assignment: `p2.first=move(p.first)` and `p2.second=move(p.second)` |
| `p.swap(p2)` | Exchange the values of `p` and `p2` |

An operation on `pair` is `noexcept` if the corresponding operations on its elements are. Similarly, copy or move operations exist for a `pair` if the corresponding operations on its elements do.

The elements `first` and `second` are members we can directly read and write. For example:

```
void f()
{
    pair<string,int> p ("Cambridge",1209);
    cout << p.first; // print "Cambridge"
    p.second += 800; // update year
    // ...
}
```

The `piecewise_construct` is the name of an object of type `piecewise_construct_t` used to distinguish between constructing a pair with members of tuple types and constructing a pair using tuples as argument lists for its first and second. For example:

```
struct Univ {
    Univ(const string& n, int r) : name{n}, rank{r} {}
    string name;
    int rank;
    string city = "unknown";
};
```

