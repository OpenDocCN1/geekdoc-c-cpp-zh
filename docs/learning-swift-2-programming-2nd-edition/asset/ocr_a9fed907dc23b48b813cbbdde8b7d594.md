```
var someInt = 5 // Inferred to be an Int
Double(someInt) + 3.141 // 8.141
```

```
var someInt = 5 // Inferred to be an Int
Float(someInt) + 3.141 // In this case 3.141 will be inferred to be a Float so
// it can combine with a Float
```

```
var someInt = 5 // Inferred to be an Int
Float(someInt) + Double(3.141) //This will throw an error and will not work
```