rely on. Use of rethrow_exception() on an exception_ptr (from different threads) does not introduce a data race.

The make_exception_ptr() could be implemented as:

```
template<typename E>
exception_ptr make_exception_ptr(E e) noexcept;
try {
throw e;
}
catch(...) {
return current_exception();
}
```

A nested_exception is class that stores an exception_ptr obtained from a call of current_exception(): nested_exception ($iso.18.8.6)

```
nested_exception ne {};
```

Default constructor: ne holds an exception_ptr

ptg10564057

to the current_exception(); noexcept

```
nested_exception ne {ne2};
```

Copy constructor: both ne and ne2 hold

an exception_ptr to the stored exception

```
ne2=ne
```