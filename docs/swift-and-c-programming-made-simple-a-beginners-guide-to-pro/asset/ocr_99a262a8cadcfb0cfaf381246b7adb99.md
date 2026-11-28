Sets also support set operations, such as intersection, union, and difference. Here's an example:

```
```swift
let fruitsSet: Set<String> = ["Apple", "Banana", "Orange"]
let commonElements = fruitsSet.intersection(vegetables) // Finding common elements

let allElements = fruitsSet.union(vegetables) // Combining all elements

let differentElements = fruitsSet.subtracting(vegetables) // Finding elements in fruitsSet but not in vegetables
```
```

# ## 7.3 Dictionaries

A dictionary is an unordered collection of key-value pairs. Each value in a dictionary is associated with a unique key. We can create dictionaries using square brackets (`[:]`) and separating the key-value pairs with commas. Here's an example:

```
```swift
var ages: [String: Int] = ["John": 25, "Alice": 30, "Bob": 27]
```
```