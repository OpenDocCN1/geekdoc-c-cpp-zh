In this case, that would lead to an immediate compile-time error as the general Select isn't defined.

A realistic use would be to select the type for a function returning the Nth element of a tuple: ptg10564057

```
template<int N, typename T1, typename T2, typename T3, typename T4> Select<N,T1,T2,T3,T4> get(Tuple<T1,T2,T3,T4>& t);
```

```
// see §28.5.2
```

```
auto x = get<2>(t); // assume that t is a Tuple
```

Here, the type of x will be whatever T3 is for the Tuple called t. Indexing into tuples is zero-based.

Using variadic templates (§28.6), we can provide a far simpler and more general select: template<unsigned N, typename... Cases>

```
// general case; never instantiated
struct select;
template<unsigned N, typename T, typename ... Cases>
struct select<N,T,Cases...> : select<N-1,Cases...> {
};
```

# Section 28.3.1.3

# Selecting among Several Types

```
template<typename T, typename ... Cases> // final case: N==0
struct select<0,T,Cases...> {
```