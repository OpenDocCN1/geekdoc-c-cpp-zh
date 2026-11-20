+   template parameters for class template can be deduced based on arguments passed to constructor

+   example:

```
std::tuple t(42, 'A');
// OK: deduced as tuple<int, char>
```

+   deduction only performed if no template arguments provided

+   example:

```
std::tuple<int> t(1, 2);
// ERROR: missing template parameter, as
// no template parameter deduction takes place
```