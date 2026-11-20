```
postfix operator +++ {}
postfix func +++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 2
    return a
}
someGin++
```