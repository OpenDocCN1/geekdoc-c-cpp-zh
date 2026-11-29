```
// getNth() remembers the type (Ret) of the Nth element
template<typename T>
static Ret& get(T& t)
// get the value element N from t's Base
{
return getNth<Ret,N-1>::get(*t.base());
}

template<typename T>
static const Ret& get(const T& t)
// get the value element N from t's Base
{
return getNth<Ret,N-1>::get(*t.base());
}
};

template<typename Ret>
struct getNth<Ret,0> {
template<typename T> static Ret& get(T& t) { return t.x; }
template<typename T> static const Ret& get(const T& t) { return t.x; }
};
```