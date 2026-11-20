```
std::vector<double> v0;
// empty vector
```

```
std::vector<double> v1(10);
// vector with 10 elements, default constructed
// (which for double means uninitialized)
```

```
std::vector<double> v2(10, 5.0);
// vector with 10 elements, each initialized to 5.0
```

```
std::vector<int> v3{1, 2, 3};
// vector with 3 elements: 1, 2, 3
// std::initializer_list (note brace brackets)
```