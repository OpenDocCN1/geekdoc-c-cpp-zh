
键，访问所有键或值，以及删除键值对。示例如下：

```swift
let containsBob = ages.keys.contains("Bob") // Checking if dictionary contains the key "Bob"

let allNames = Array(ages.keys) // Array of all keys
let allAges = Array(ages.values) // Array of all values

ages.removeValue(forKey: "Charlie") // Removing the key-value pair for the key "Charlie"
```

## 结论

在本章中，我们探讨了 Swift 的集合类型：数组、集合和字典。我们学习了如何创建和操作这些集合，访问它们的元素，执行常见操作，并利用其独特功能。

集合是任何编程语言中组织和处理数据的基础。

## 第 8 章：Swift 中的错误处理

在本章中，我们将探讨 Swift 中的错误处理。错误处理允许我们优雅地处理并从程序执行期间可能发生的错误中恢复。Swift 提供了用于处理错误的强大机制，包括 `throw` 关键字、`try` 语句和 `catch` 块。

### 8.1 抛出和处理错误

在 Swift 中，我们可以通过创建符合 `Error` 协议的枚举来定义自定义错误。示例如下：

```swift
enum LoginError: Error {
    case invalidUsername
    case invalidPassword
    case accountLocked
}
```

在此代码片段中，我们定义了一个自定义错误类型 `LoginError`，用于表示不同的登录相关错误。

要抛出错误，我们使用 `throw` 关键字，后跟错误值。以下是一个抛出错误的函数示例：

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

在上述代码中，如果 `username` 为空，我们抛出 `invalidUsername` 错误；如果 `password` 为空，我们抛出 `invalidPassword` 错误。

要处理抛出的错误，我们使用 `do-catch` 语句。在 `do` 块中，我们编写可能抛出错误的代码；在 `catch` 块中，我们处理抛出的错误。示例如下：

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

在此代码片段中，我们在 `do` 块中调用 `login` 函数。如果抛出错误，它会根据错误类型在相应的 `catch` 块中被捕获。如果没有任何特定错误类型匹配，最后的 `catch` 块将捕获任何剩余错误。

### 8.2 错误传递

在 Swift 中，我们还可以在函数声明中使用 `throws` 关键字将错误从函数传播到其调用者。这允许调用者处理错误或将其进一步传播。让我们看一个示例：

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

在此代码片段中，如果用户名太短，`validateUsername` 函数会抛出错误。`register` 函数调用 `validateUsername`，如果发生错误则会传播该错误。如果密码也无效，则会抛出 `invalidPassword` 错误。

### 8.3 使用可选值处理错误

Swift 提供了一种使用可选值进行错误处理的替代方法。与抛出错误不同，函数可以返回一个可选值，以指示操作的成功或失败。当失败是预期且常见的场景时，这很有用。

示例如下：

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

在此代码片段中，`divide` 函数返回一个可选的 `Int` 值。如果除法成功，结果会被包装在可选值中并可以安全解包。如果发生除以零的情况，则返回 `nil`。

## 结论

在本章中，我们探讨了 Swift 中的错误处理。我们学习了如何定义自定义错误，使用 `throw`、`try` 和 `catch` 关键字抛出和处理错误，在函数之间传播错误，以及使用可选值处理错误。

## 第 9 章：Swift 中的继承与多态

在本章中，我们将探讨 Swift 编程中的继承和多态概念。继承允许我们基于现有类创建新类，而多态使我们能够互换使用不同类的对象。这些特性促进了我们程序中的代码复用、可扩展性和灵活性。

### 9.1 继承

在 Swift 中，类可以从其他类继承属性和方法，形成继承层次结构。子类继承其超类的特征，并可以添加自己的其他功能。

要定义一个继承自另一个类的类，我们使用冒号（`:`）后跟超类的名称。示例如下：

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

在此代码片段中，我们有一个带有 `brand` 属性和 `drive` 方法的 `Vehicle` 类。`Car` 类继承自 `Vehicle` 并添加了 `numberOfDoors` 属性。它还重写了 `drive` 方法以提供自己的实现。

我们可以创建子类的实例，并访问继承的和子类特定的属性和方法。示例如下：

```swift
let car = Car(brand: "Toyota", numberOfDoors: 4)
print(car.brand) // Output: Toyota
print(car.numberOfDoors) // Output: 4
car.drive() // Output: The car is driving.
```

在此代码片段中，我们创建一个 `Car` 实例并访问其 `brand` 和 `numberOfDoors` 属性。我们还调用 `drive` 方法，该方法在 `Car` 类中被重写。

### 9.2 多态

多态允许将不同类的对象视为共同超类的对象，为我们的代码提供灵活性和模块化。通过多态，我们可以编写针对超类类型操作但可应用于任何子类实例的代码。

让我们扩展之前的示例来演示多态：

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

在此更新的代码片段中，我们引入了另一个继承自 `Vehicle` 的 `Motorcycle` 类。我们创建 `Car` 和 `Motorcycle` 的实例，并将它们存储在 `Vehicle` 类型的数组中。

`for` 循环遍历数组并对每个对象调用 `drive` 方法。尽管它们属于不同的子类类型，但多态允许我们将 `Car` 和 `Motorcycle` 对象视为 `Vehicle` 对象，并调用相应的重写 `drive` 方法。

代码的输出将是：
