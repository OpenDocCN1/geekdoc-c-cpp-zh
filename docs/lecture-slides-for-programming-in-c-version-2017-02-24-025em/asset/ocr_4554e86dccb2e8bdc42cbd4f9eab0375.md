+   - What is wrong with the following code?

```
```cpp
std::vector<int> getVector() {
    std::vector<int> v;
    // calculate v
    return std::move(v);
}
```
```

+   - Due to the use of std::move, the type of the expression in the return statement does not match the function return type (i.e., std::vector<int> versus std::vector<int>&&).

+   - RVO/NRVO can only be applied if the type of the expression in the return statement matches the function return type.

+   - So, RVO/NRVO cannot be applied in this case.

+   - If the types would not have matched anyways (e.g., a two-element std::tuple and a std::pair), std::move would be reasonable to employ.