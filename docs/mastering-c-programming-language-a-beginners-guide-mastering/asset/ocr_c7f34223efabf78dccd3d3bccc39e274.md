```
{
    t.stable_sort();
}
```

```
template<typename D>
auto stable_sort(D& d, pick<1>)
-> decltype( d.sort(), void() )
{
    d.sort();
}
```

```
// this helper will be picked last
template<typename D>
auto stable_sort(T& d, pick<0>)
-> decltype( std::stable_
sort(std::begin(t), std::end(t),
void() )
{
    // the container have neither
    a member sort, nor member stable_sort
    std::stable_sort(std::begin(d),
    std::end(d));
}
```

```
// The user invokes this function.
// With the aid of "tags", it will route
// the call to the appropriate
// implementation.template<typename D>
// void stable_sort(D& d)
{
```