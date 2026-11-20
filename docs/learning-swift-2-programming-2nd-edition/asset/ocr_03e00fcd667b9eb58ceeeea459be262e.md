```
func sumAndCeiling(a: Int, b: Int) -> (Int, Int) {
    let ceiling = a > b ? a : b
    let sum = a + b
    return (sum, ceiling)
}
```