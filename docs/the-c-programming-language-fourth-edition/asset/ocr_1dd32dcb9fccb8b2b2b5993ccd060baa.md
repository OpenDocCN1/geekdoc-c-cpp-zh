# Is X a function?

A type trait returns a value that is used as a Boolean. To access that value, use the suffix ::value.

For example:

```
template<typename T>
void f(T& a)
{
static_assert(std::is_floating_point<T>::value ,"FP type expected");
// ...
}
```

If you tire of the ::value notation, define a constexpr function (§28.2.2):

```
template<typename T>
constexpr bool Is_floating_point<T>()
{
return std::is_floating_point<T>::value;
}
```

```
template<typename T>
void f(T& a)
{
static_assert(Is_floating_point<T>(),"FP type expected"); ptg10564057
// ...
```