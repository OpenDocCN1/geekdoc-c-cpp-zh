
key, accessing all keys or values, and removing key-value pairs. Here's an example:

```swift
let containsBob = ages.keys.contains("Bob") // Checking if dictionary contains the key "Bob"

let allNames = Array(ages.keys) // Array of all keys
let allAges = Array(ages.values) // Array of all values

ages.removeValue(forKey: "Charlie") // Removing the key-value pair for the key "Charlie"
```

## Conclusion

In this chapter, we explored Swift's collection types: arrays, sets, and dictionaries. We learned how to create and manipulate these collections, access their elements, perform common operations, and utilize their unique features.

Collections are fundamental for organizing and working with data in any programming language.

## Chapter 8: Error Handling in Swift

In this chapter, we will explore error handling in Swift. Error handling allows us to gracefully handle and recover from errors that can occur during the execution of our programs. Swift provides robust mechanisms for working with errors, including the `throw` keyword, `try` statement, and `catch` block.

### 8.1 Throwing and Handling Errors

In Swift, we can define our custom errors by creating an enumeration that conforms to the `Error` protocol. Here's an example:

```swift
enum LoginError: Error {
    case invalidUsername
    case invalidPassword
    case accountLocked
}
```

In this code snippet, we define a custom error type `LoginError` that represents different login-related errors.

To throw an error, we use the `throw` keyword followed by the error value. Here's an example of a function that throws an error:

```swift
func login(username: String, password: String) throws {
    if username.isEmpty {
        throw LoginError.invalidUsername
    }

    if password.isEmpty {
        throw LoginError.invalidPassword
    }

    // Perform login logic
}
```

In the above code, if the `username` is empty, we throw the `invalidUsername` error, and if the `password` is empty, we throw the `invalidPassword` error.

To handle thrown errors, we use the `do-catch` statement. Inside the `do` block, we write the code that can potentially throw an error, and inside the `catch` block, we handle the thrown error. Here's an example:

```swift
do {
    try login(username: "john", password: "password")
    print("Login successful!")
} catch LoginError.invalidUsername {
    print("Invalid username!")
} catch LoginError.invalidPassword {
    print("Invalid password!")
} catch {
    print("An error occurred: \(error)")
}
```

In this code snippet, we call the `login` function inside the `do` block. If an error is thrown, it is caught in the appropriate `catch` block based on the type of the error. If none of the specific error types match, the last `catch` block catches any remaining errors.

### 8.2 Propagating Errors

In Swift, we can also propagate errors from a function to its caller using the `throws` keyword in the function declaration. This allows the caller to handle the errors or propagate them further. Let's take a look at an example:

```swift
func validateUsername(_ username: String) throws {
    if username.count < 6 {
        throw LoginError.invalidUsername
    }

    // Perform validation logic
}

func register(username: String, password: String) throws {
    try validateUsername(username)

    if password.count < 8 {
        throw LoginError.invalidPassword
    }

    // Perform registration logic
}
```

In this code snippet, the `validateUsername` function throws an error if the username is too short. The `register` function calls `validateUsername` and propagates the error if it occurs. If the password is also invalid, the `invalidPassword` error is thrown.

### 8.3 Handling Errors with Optional Values

Swift provides an alternative approach to error handling using optional values. Instead of throwing errors, a function can return an optional value that indicates the success or failure of the operation. This is useful when the failure is an expected and common scenario.

Here's an example:

```swift
func divide(_ a: Int, by b: Int) -> Int? {
    guard b != 0 else {
        return nil // Division by zero is not possible
    }

    return a / b
}

if let result = divide(10, by: 2) {
    print("Result: \(result)") // Output: Result: 5
} else {
    print("Division by zero!")
}
```

In this code snippet, the `divide` function returns an optional `Int` value. If the division is successful, the result is wrapped in the optional and can be safely unwrapped. If the division by zero occurs, `nil` is returned.

## Conclusion

In this chapter, we explored error handling in Swift. We learned how to define custom errors, throw and handle errors using the `throw`, `try`, and `catch` keywords, propagate errors between functions, and handle errors with optional values.

## Chapter 9: Inheritance and Polymorphism in Swift

In this chapter, we will explore the concepts of inheritance and polymorphism in Swift programming. Inheritance allows us to create new classes based on existing ones, while polymorphism enables us to use objects of different classes interchangeably. These features promote code reuse, extensibility, and flexibility in our programs.

### 9.1 Inheritance

In Swift, classes can inherit properties and methods from other classes, forming an inheritance hierarchy. The subclass inherits the characteristics of its superclass and can add its own additional features.

To define a class that inherits from another class, we use the colon (`:`) followed by the name of the superclass. Here's an example:

```swift
class Vehicle {
    var brand: String

    init(brand: String) {
        self.brand = brand
    }

    func drive() {
        print("The vehicle is driving.")
    }
}

class Car: Vehicle {
    var numberOfDoors: Int

    init(brand: String, numberOfDoors: Int) {
        self.numberOfDoors = numberOfDoors
        super.init(brand: brand)
    }

    override func drive() {
        print("The car is driving.")
    }
}
```

In this code snippet, we have a `Vehicle` class with a `brand` property and a `drive` method. The `Car` class inherits from `Vehicle` and adds a `numberOfDoors` property. It also overrides the `drive` method to provide its own implementation.

We can create instances of the subclass and access both inherited and subclass-specific properties and methods. Here's an example:

```swift
let car = Car(brand: "Toyota", numberOfDoors: 4)
print(car.brand) // Output: Toyota
print(car.numberOfDoors) // Output: 4
car.drive() // Output: The car is driving.
```

In this code snippet, we create a `Car` instance and access its `brand` and `numberOfDoors` properties. We also call the `drive` method, which is overridden in the `Car` class.

### 9.2 Polymorphism

Polymorphism allows objects of different classes to be treated as objects of a common superclass, providing flexibility and modularity in our code. Through polymorphism, we can write code that operates on the superclass type but can be applied to any subclass instances.

Let's extend our previous example to demonstrate polymorphism:

```swift
class Motorcycle: Vehicle {
    override func drive() {
        print("The motorcycle is driving.")
    }
}

let motorcycle = Motorcycle(brand: "Honda")
let vehicles: [Vehicle] = [car, motorcycle]

for vehicle in vehicles {
    vehicle.drive()
}
```

In this updated code snippet, we introduce a `Motorcycle` class that also inherits from `Vehicle`. We create instances of both `Car` and `Motorcycle` and store them in an array of `Vehicle` type.

The `for` loop iterates through the array and calls the `drive` method on each object. Despite being of different subclass types, polymorphism allows us to treat both `Car` and `Motorcycle` objects as `Vehicle` objects and invoke the appropriate overridden `drive` method.

The output of the code will be:
