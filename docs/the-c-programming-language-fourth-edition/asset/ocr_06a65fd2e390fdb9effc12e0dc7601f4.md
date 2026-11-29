```
*/

typedef tuple<Tail...> inherited;

public:

constexpr tuple() { } // default: the empty tuple

// Construct tuple from separate arguments:

tuple(Add_const_reference<Head> v, Add_const_reference<Tail> ...
vtail)

: m_head(v), inherited(vtail...) { }

// Construct tuple from another tuple:

template<typename... VValues>

tuple(const tuple<VValues...>& other)

: m_head(other.head()), inherited(other.tail()) { }

816 Metaprogramming

Chapter 28

template<typename... VValues>

tuple& operator=(const tuple<VValues...>& other) // assignment
{

m_head = other.head();

tail() = other.tail();

return *this;

}
```