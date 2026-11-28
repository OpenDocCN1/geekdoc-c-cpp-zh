key, accessing all keys or values, and removing key-value pairs. Here's an example:

```
```swift
let containsBob = ages.keys.contains("Bob") // Checking if
dictionary contains the key "Bob"

let allNames = Array(ages.keys) // Array of all keys
let allAges = Array(ages.values) // Array of all values

ages.removeValue(forKey: "Charlie") // Removing the key-
value pair for the key "Charlie"
```
```

# ## Conclusion

In this chapter, we explored Swift's collection types: arrays,
sets, and dictionaries. We learned how to create and
manipulate these collections, access their elements,
perform common operations, and utilize their unique
features.

Collections are fundamental for organizing and working with
data in any programming language.