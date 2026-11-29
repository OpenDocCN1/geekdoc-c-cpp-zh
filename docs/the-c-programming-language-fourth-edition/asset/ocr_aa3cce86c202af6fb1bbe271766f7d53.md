A weak_ptr has to be converted to a shared_ptr to access “its” object, so it provides relatively few operations:

# weak_ptr<T> (§iso.20.7.2.3)

cp is the contained pointer; wuc is the weak use count

```
weak_ptr wp {};
```

Default constructor: cp=nullptr; constexpr; noexcept

```
weak_ptr wp {pp};
```

Copy constructor: cp=pp.cp; ++wuc;

pp is a weak_ptr or a shared_ptr; noexcept

```
wp.~weak_ptr()
```

Destructor: no effect on *cp; --wuc

```
wp=pp
```

Copy: decrease wuc and set wp to pp: weak_ptr(pp).swap(wp); pp is a weak_ptr or a shared_ptr; noexcept

ptg10564057

```
wp.swap(wp2)
```

Exchange wp’s and wp2’s values; noexcept

```
wp.reset()
```

Decrease wuc and set wp to nullptr:

```
weak_ptr{}.swap(wp); noexcept
```