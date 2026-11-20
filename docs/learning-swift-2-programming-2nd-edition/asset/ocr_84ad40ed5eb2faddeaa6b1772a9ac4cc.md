```
```swift
var mapRow1 = [Int](count:10, repeatedValue:0)
var cols = 10
var rows = 10
var map = [[Int]]()
for row in 0..<rows {
    var newRow = [Int](count:cols, repeatedValue:0)
    map.append(newRow)
}
print(map)
```
```