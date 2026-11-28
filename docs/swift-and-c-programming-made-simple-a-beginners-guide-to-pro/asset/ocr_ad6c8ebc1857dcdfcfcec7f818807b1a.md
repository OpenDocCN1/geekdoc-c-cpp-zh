The `switch` statement allows us to evaluate multiple possible conditions and execute the corresponding block of code based on the matching condition. Here's an example:

```
```swift
var day = "Monday"

switch day {
case "Monday":
    print("It's the start of the week.")
case "Friday":
    print("It's the end of the week.")
default:
    print("It's another day of the week.")
}
```
```

In the above code, we evaluate the value of the `day` variable and execute the corresponding block of code based on the matching condition. If none of the conditions match, the `default` block is executed.

We can use various matching patterns in a `switch` statement, including ranges, tuples, and value binding. This allows for more flexible and powerful control flow.