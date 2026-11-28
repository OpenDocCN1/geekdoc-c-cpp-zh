```
greet(person: "John", with: "Hello") // Output: Hello, John!
...
```

In this code snippet, the function `greet` takes two named parameters: `person` and `greeting`. When calling the function, we provide values for each parameter, making the code more readable and self-explanatory.

# ## 5.2.2 Default Parameters

Swift allows us to assign default values to function parameters. These default values are used when the caller does not provide a value for that parameter. Here's an example:

```
```swift
func greet(person: String, with greeting: String = "Hello") {
    print("\(greeting), \(person)!")
}
```

greet(person: "John") // Output: Hello, John!
greet(person: "Alice", with: "Hi") // Output: Hi, Alice!
```
```

In this code snippet, the parameter `greeting` has a default value of `Hello`. If no value is passed for `greeting`, it