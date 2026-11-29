```
// write { 1.1, 42, a }
```

```
auto xx = get<0>(x); // xx is a double
```

The idea is to index the elements, starting from 0, in such a way that the element selection is done at compile time and we preserve all type information.

The get() function constructs an object of type getNth<T,int> . The job of getNth<X,N> is to return a reference to the Nth element, which is assumed to have type X. Given such a helper, we can define get():

```
ptg10564057
```

```
template<int N, typename T1, typename T2, typename T3, typename
T4> Select<N, T1, T2, T3, T4>& get(Tuple<T1, T2, T3, T4>& t)
{
return getNth<Select<N, T1, T2, T3, T4>,N>::get(t);
}
```

The definition of getNth is a variant of the usual recursion from N down to the specialization for 0: template<typename Ret, int N>

```
struct getNth {
// getNth() remembers the type (Ret) of the Nth element
template<typename T>
static Ret& get(T& t)
// get the value element N from t's Base
{
return getNth<Ret,N-1>::get(*t.base()));
```