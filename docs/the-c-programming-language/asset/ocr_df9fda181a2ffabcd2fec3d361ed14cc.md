information is lost in the conversion.

In general, it is wise to be sparing in the introduction of conversion operators. When used in excess, they lead to ambiguities. Such ambiguities are caught by the compiler, but they can be a nuisance to resolve. Probably the best idea is initially to do conversions by named functions, such as `X::make_int()`. If such a function becomes popular enough to make explicit use inelegant, it can be replaced by a conversion operator `X::operator int()`.

If both user-defined conversions and user-defined operators are defined, it is possible to get ambiguities between the user-defined operators and the built-in operators. For example:

```
```cpp
int operator+(Tiny,Tiny);

void f(Tiny t, int i)
{
      t+i;   // error, ambiguous: “operator+(Tiny,Tiny)” or “int(t)+i”?
}
```
```

It is therefore often best to rely on user-defined conversions or user-defined operators for a given type, but not both.

# 18.4.2 explicit Conversion Operators

Conversion operators tend to be defined so that they can be used everywhere. However, it is possible to declare a conversion operator `explicit` and have it apply only for direct initialization (§16.2.6), where an equivalent `explicit` constructor would have been used. For example, the standard-library `unique_ptr` (§5.2.1, §34.3.1) has an explicit conversion to `bool`:

```
```cpp
template <typename T, typename D = default_deleter<T>>
class unique_ptr {
public:
      // …
      explicit operator bool() const noexcept;    // does *this hold a pointer (that is not nullptr)?
      // …
};
```
```

The reason to declare this conversion operator `explicit` is to avoid its use in surprising contexts. Consider:

```
```cpp
void use(unique_ptr<Record> p, unique_ptr<int> q)
{
      if (ip)                // OK: we want this use
          throw Invalid_unique_ptr();

      bool b = p;            // error, suspicious use
      int x = p+q;           // error; we definitely don't want this
}
```
```

Had `unique_ptr`'s conversion to bool not been `explicit`, the last two definitions would have compiled. The value of b would have become `true` (and the value of x would have become 1 or 2 (depending on whether q was valid or not).