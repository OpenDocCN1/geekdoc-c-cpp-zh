```
```
if Bool(1) { // 1 in an Int and can't be converted to a boolean
    print("Duh it works!")
}

var a = [1,2,3]
if Bool(a.count){ // a.count is an Int and can't be converted to a boolean
    print("YES")
}
```
```