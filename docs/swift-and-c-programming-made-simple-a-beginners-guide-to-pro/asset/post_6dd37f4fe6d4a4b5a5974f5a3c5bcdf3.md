
## Chapter 6: Object-Oriented Programming in Swift

In this chapter, we will dive into object-oriented programming (OOP) in Swift. Object-oriented programming is a programming paradigm that organizes code around objects, which encapsulate data and behavior. Swift fully supports OOP concepts, including classes, objects, inheritance, and more.

### 6.1 Classes and Objects

In Swift, a class is a blueprint for creating objects. It defines the properties and methods that objects of that class will have. Let's take a look at an example:

```swift
class Person {
var name: String
var age: Int

init(name: String, age: Int) {
self.name = name
self.age = age
}
}

func introduce() {
    print("Hi, my name is \(name) and I am \(age) years old.")
    }
}
// Creating an object of the Person class
let person = Person(name: "John", age: 25)
person.introduce() // Output: Hi, my name is John and I am 25 years old.
...
```

In this code snippet, we define a `Person` class with two properties: `name` and `age`. We also provide an initializer (`init`) to set the initial values of these properties. Additionally, we have a method `introduce()` that prints out a personalized introduction using the stored properties.

To create an object of the `Person` class, we use the initializer `Person(name: "John", age: 25)`. We can then access the properties and methods of the object using dot notation, such as `person.introduce()`.

### 6.2 Inheritance

Inheritance is a fundamental concept in OOP that allows classes to inherit properties and methods from other classes. In Swift, we can create a subclass that inherits from a superclass. Let's see an example:

```swift
class Student: Person {
    var studentID: String

    init(name: String, age: Int, studentID: String) {
        self.studentID = studentID
        super.init(name: name, age: age)
    }

    override func introduce() {
        print("Hi, my name is \(name), I am \(age) years old, and my student ID is \(studentID).")
    }
}

// Creating an object of the Student class
let student = Student(name: "Alice", age: 20, studentID: "12345")
student.introduce() // Output: Hi, my name is Alice, I am 20 years old, and my student ID is 12345.
```

In this code snippet, we define a `Student` class that inherits from the `Person` class using the colon (`:`) notation. The `Student` class adds an additional property `studentID` and overrides the `introduce()` method to provide a customized introduction.

To initialize the `Student` object, we use the initializer `Student(name: "Alice", age: 20, studentID: "12345")`. We can access both the inherited properties from the `Person` class (`name` and `age`) as well as the new property `studentID` specific to the `Student` class.

### 6.3 Access Control

Swift provides access control modifiers to restrict the access to properties, methods, and classes. There are three access levels:

- `public`: Allows access from any source file in the module or from another module that imports the current module.
- `internal`: Allows access from any source file in the module but not from outside the module.
- `private`: Restricts access to the same source file where the entity is defined.

Here's an example:

```swift
public class PublicClass {
    internal var internalProperty: String
    private var privateProperty: Int

    public init() {
        internalProperty = "Internal"
        privateProperty = 10
    }

    fileprivate func privateMethod() {
        print("This is a private method.")
    }
}

let publicObject = PublicClass()
print(publicObject.internalProperty) // Output: Internal
...
```

In this code snippet, we have a `PublicClass` with different access control modifiers applied. The `internalProperty` can be accessed within the module, but not from outside. The `privateProperty` is restricted to the class itself.

### Conclusion

In this chapter, we explored object-oriented programming in Swift. We learned about classes, objects, inheritance, and access control. Object-oriented programming allows us to create reusable and modular code by organizing data and behavior into objects.

## Chapter 7: Swift Arrays and Dictionaries

In this chapter, we will delve into Swift's collection types, which allow us to store and manipulate groups of values. Swift provides several collection types, including arrays, sets, and dictionaries, each with their unique characteristics and use cases.

### 7.1 Arrays

An array is an ordered collection of values of the same type. We can create arrays using square brackets (`[ ]`) and separate the values with commas. Here's an example:

```swift
var fruits: [String] = ["Apple", "Banana", "Orange"]
```

In this code snippet, we create an array of strings called `fruits` and initialize it with three values.

We can access individual elements of an array using subscript notation. The index starts from zero. Here's an example:

```swift
let firstFruit = fruits[0] // Accessing the first element
print(firstFruit) // Output: Apple
```

We can also modify elements or add new elements to an array using subscript notation. Here's an example:

```swift
fruits[1] = "Mango" // Modifying the second element
fruits.append("Grapes") // Adding a new element at the end
```

Arrays also provide various methods and properties for common operations, such as counting elements, checking for the presence of an element, and sorting. Here's an example:

```swift
let count = fruits.count // Number of elements in the array
let containsBanana = fruits.contains("Banana") // Checking if array contains "Banana"

fruits.sort() // Sorting the array in ascending order
```

### 7.2 Sets

A set is an unordered collection of unique values. Each value in a set must be unique and hashable. We can create sets using curly braces (`{}`) and separating the values with commas. Here's an example:

```swift
var vegetables: Set<String> = ["Carrot", "Broccoli", "Spinach"]
```

In this code snippet, we create a set of strings called `vegetables` and initialize it with three values.

Sets provide efficient membership operations, such as checking if a value is present or removing duplicates. Here's an example:

```swift
let containsBroccoli = vegetables.contains("Broccoli") // Checking if set contains "Broccoli"
vegetables.insert("Cabbage") // Adding a new element to the set
vegetables.insert("Broccoli") // Trying to add a duplicate element
```

Sets also support set operations, such as intersection, union, and difference. Here's an example:

```swift
let fruitsSet: Set<String> = ["Apple", "Banana", "Orange"]
let commonElements = fruitsSet.intersection(vegetables) // Finding common elements

let allElements = fruitsSet.union(vegetables) // Combining all elements

let differentElements = fruitsSet.subtracting(vegetables) // Finding elements in fruitsSet but not in vegetables
```

### 7.3 Dictionaries

A dictionary is an unordered collection of key-value pairs. Each value in a dictionary is associated with a unique key. We can create dictionaries using square brackets (`[:]`) and separating the key-value pairs with commas. Here's an example:

```swift
var ages: [String: Int] = ["John": 25, "Alice": 30, "Bob": 27]
```

In this code snippet, we create a dictionary called `ages` where the keys are strings (representing names) and the values are integers (representing ages).

We can access the values of a dictionary using subscript notation with the corresponding key. Here's an example:

```swift
let johnAge = ages["John"]

// Accessing the value for the key "John"
print(johnAge) // Output: Optional(25)
```

We can also modify values or add new key-value pairs to a dictionary using subscript notation. Here's an example:

```swift
ages["Alice"] = 31 // Modifying the value for the key "Alice"
ages["Charlie"] = 35 // Adding a new key-value pair
```

Dictionaries also provide various methods and properties for common operations, such as checking for the presence of a
