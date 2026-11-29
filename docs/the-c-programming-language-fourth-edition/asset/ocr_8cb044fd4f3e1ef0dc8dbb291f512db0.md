```
auto temp(F f, A a) -> Result_of<F(A)>
{
// ...
}
```

```
void f4()
{
temp(ff,1);
temp(fx,'a');
temp(Fct(),"Ulysses");
}
```

Note that the function ff is converted to a pointer function in the call, so the reliance on pointers to ptg10564057 functions in Result_of isn't as odd as it may seem at first.

```
declval() (§iso.20.2.4)
```

```
declval<T>()
```

Returns an rvalue for T: typename add_r_value_reference<T>::type; never use a return value of declval

The declval() type function is unusual in the standard library because it is actually a function (without users needing to wrap it). It returns a value that must never be used. The intent is to use declval<X> as a type where the type of a variable of type X is needed. For example: template<typename T, size_t N>