| Library Supported Language Features | | |
|---|---|---|
| `<new>` | `new` and `delete` | §11.2 |
| `<typeinfo>` | `typeid()` and `type_info` | §22.5 |
| `<iterator>` | Range-for | §30.3.2 |
| `<initializer_list>` | `initializer_list` | §30.3.1 |

# ### 30.3.1 initializer_list Support

A {}-list is converted into an object of type std::initializer_list<T> according to the rules described in §11.3. In <initializer_list>, we find initializer_list:

```
```cpp
template<typename T>
class initializer_list {    // §iso.18.9
public:
    using value_type = T;
    using reference = const T&;    // note const: initializer_list elements are immutable
    using const_reference = const T&;
    using size_type = size_t;
    using iterator = const T*;
    using const_iterator = const T*;

    initializer_list() noexcept;

    size_t size() const noexcept;    // number of elements
    const T* begin() const noexcept; // first element
    const T* end() const noexcept;   // one-past-last element
};

template<typename T>
const T* begin(initializer_list<T> lst) noexcept { return lst.begin(); }
template<typename T>
const T* end(initializer_list<T> lst) noexcept { return lst.end(); }
```
```

Unfortunately, initializer_list does not offer a subscript operator. If you want to use [] rather than *, subscript a pointer:

```
```cpp
void f(initializer_list<int> lst)
{
    for(int i=0; i<lst.size(); ++i)
        cout << lst[i] << '\n';    // error

    const int* p = lst.begin();
    for(int i=0; i<lst.size(); ++i)
        cout << p[i] << '\n';    // OK
}
```
```

Naturally, an initializer_list can also be used by a range-for. For example: