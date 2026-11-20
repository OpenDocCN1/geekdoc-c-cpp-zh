```
```cpp
int main() {
    static double a[M][N];
    std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
    std::cout << naive_sum(a) << '\n';
    static double b[M][N];
    std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
    std::cout << improved_sum(b) << '\n';
}
```
```