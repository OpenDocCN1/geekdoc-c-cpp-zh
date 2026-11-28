In the above code, we declare a function `addNumbers` that takes two parameters `a` and `b` of type `Int` and returns an `Int`. Inside the function, we calculate the sum of `a` and `b` and return the result.

To invoke (call) a function, we use its name followed by parentheses, and pass the required arguments. The return value of the function can be stored in a variable for further use.

# ## 5.2 Function Parameters

Functions in Swift can have parameters, which are placeholders for values that are passed into the function when it is invoked. There are two types of parameters: **named** parameters and **unnamed** parameters (also known as **arguments**).

# ### 5.2.1 Named Parameters

Named parameters provide a descriptive label for each argument when calling a function. They make function calls more readable and expressive. Here's an example:

```
```swift
func greet(person: String, with greeting: String) {
    print("\(greeting), \(person)!")
}
```
```