

## 第 4 章：控制流语句

在本章中，我们将探讨 Swift 中的控制流语句。控制流语句允许我们通过基于某些条件做出决策和重复某些代码块来控制代码的执行。理解控制流对于构建动态和交互式程序至关重要。

### 4.1 条件语句：if、else if、else

条件语句允许我们基于某些条件执行不同的代码块。`if` 语句是条件语句最基本的形式。以下是一个示例：

```swift
var age = 18

if age >= 18 {
    print("You are eligible to vote.")
}
```

在上述代码中，我们检查 `age` 是否大于或等于 18。如果条件为真，则执行花括号 `{ }` 内的代码，并打印消息 "You are eligible to vote."。

我们还可以使用 `else if` 和 `else` 子句来提供替代条件和操作。以下是一个示例：

```swift
var age = 16

if age >= 18 {
    print("You are eligible to vote.")
} else if age >= 16 {
    print("You can apply for a driving permit.")
} else {
    print("You are too young for voting or driving.")
}
```

在此代码片段中，我们使用 `if`、`else if` 和 `else` 检查多个条件。根据年龄，会打印不同的消息。

### 4.2 switch 语句

`switch` 语句允许我们评估多个可能的条件，并根据匹配条件执行相应的代码块。以下是一个示例：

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

在上述代码中，我们评估 `day` 变量的值，并根据匹配条件执行相应的代码块。如果没有任何条件匹配，则执行 `default` 块。

我们可以在 `switch` 语句中使用各种匹配模式，包括范围、元组和值绑定。这允许更灵活和强大的控制流。

### 4.3 循环：for-in、while、repeat-while

循环用于多次重复执行一段代码。Swift 提供三种类型的循环：`for-in`、`while` 和 `repeat-while`。

`for-in` 循环允许我们遍历序列或集合中的元素。以下是一个示例：

```swift
for number in 1...5 {
    print(number)
}
```

在此代码片段中，我们遍历范围 `1...5` 并打印每个数字。

`while` 循环在给定条件为真时重复执行一段代码。以下是一个示例：

```swift
var count = 0

while count < 5 {
    print(count)
    count += 1
}
```

在上述代码中，只要 `count` 小于 5，我们就会反复打印 `count` 的值。`count` 的值在循环内递增，以最终终止循环。

`repeat-while` 循环与 `while` 循环类似，但略有不同。在 `repeat-while` 循环中，条件在循环结束时检查。这保证了循环至少会执行一次。以下是一个示例：

```swift
var i = 0
repeat {
    print(i)
    i += 1
} while i < 5
```

在此代码片段中，我们打印 `i` 的值并在循环内将其递增。由于条件在循环结束时检查，循环至少会执行一次。

### 结论

在本章中，我们探讨了 Swift 中的控制流语句。我们了解了条件语句（`if`、`else if`、`else`）和 `switch` 语句，用于基于不同条件做出决策。我们还了解了不同类型的循环（`for-in`、`while`、`repeat-while`），用于重复执行代码块。

控制流语句是构建动态和交互式程序的强大工具。在下一章中，我们将深入探讨函数，函数允许我们封装可重用的代码块。准备好提升你的 Swift 编程技能吧！

## 第 5 章：函数

在本章中，我们将探讨 Swift 中的函数。函数是执行特定任务的可重用代码块。它们允许我们组织代码，使其更加模块化，并提高代码的可重用性。

### 5.1 函数声明与调用

在 Swift 中，我们使用 `func` 关键字声明函数，后跟函数名、一组括号 `()` 和返回类型（如果适用）。以下是一个添加两个数字并返回结果的函数示例：

```swift
func addNumbers(_ a: Int, _ b: Int) -> Int {
    let sum = a + b
    return sum
}

let result = addNumbers(5, 3)
print(result) // Output: 8
```

在上述代码中，我们声明了一个名为 `addNumbers` 的函数，它接受两个类型为 `Int` 的参数 `a` 和 `b`，并返回一个 `Int`。在函数内部，我们计算 `a` 和 `b` 的和并返回结果。

要调用（执行）函数，我们使用其名称后跟括号，并传递所需的参数。函数的返回值可以存储在变量中以供进一步使用。

### 5.2 函数参数

Swift 中的函数可以有参数，参数是在调用函数时传递给函数的值的占位符。参数有两种类型：**具名**参数和**未命名**参数（也称为**实参**）。

#### 5.2.1 具名参数

具名参数在调用函数时为每个参数提供描述性标签。它们使函数调用更具可读性和表达性。以下是一个示例：

```swift
func greet(person: String, with greeting: String) {
    print("\(greeting), \(person)!")
}
```

```swift
greet(person: "John", with: "Hello") // Output: Hello, John!
```

在此代码片段中，函数 `greet` 接受两个具名参数：`person` 和 `greeting`。调用函数时，我们为每个参数提供值，使代码更具可读性和自解释性。

#### 5.2.2 默认参数

Swift 允许我们为函数参数分配默认值。当调用者未为该参数提供值时，将使用这些默认值。以下是一个示例：

```swift
func greet(person: String, with greeting: String = "Hello") {
    print("\(greeting), \(person)!")
}

greet(person: "John") // Output: Hello, John!
greet(person: "Alice", with: "Hi") // Output: Hi, Alice!
```

在此代码片段中，参数 `greeting` 的默认值为 `Hello`。如果未为 `greeting` 传递值，则使用默认值。但是，如果提供了值，则会覆盖默认值。

### 5.3 函数返回类型

Swift 中的函数可以使用箭头（`->`）表示法返回特定类型的值。以下是一个示例：

```swift
func multiply(_ a: Int, _ b: Int) -> Int {
    return a * b
}

let result = multiply(4, 3)
print(result) // Output: 12
```

在此代码片段中，函数 `multiply` 接受两个类型为 `Int` 的参数 `a` 和 `b`，并将它们的乘积作为 `Int` 返回。

如果函数不需要返回值，其返回类型可以指定为 `Void`，即空元组 `()`。

### 5.4 函数作用域

在函数内部声明的变量和常量具有**局部作用域**，这意味着它们只能在该函数内访问。以下是一个示例：

```swift
func printMessage() {
  let message = "Hello, world!"
  print(message)
}
```

```swift
printMessage() // Output: Hello, world!
print(message) // Error: Use of unresolved identifier 'message'
```

在此代码片段中，变量 `message` 定义在 `printMessage` 函数内部，只能在该函数内访问。尝试在函数外访问它会导致错误。

### 结论

在本章中，我们探讨了 Swift 中的函数。我们学习了如何声明和调用函数、使用具名参数和默认参数、指定返回类型以及理解函数内变量的作用域。

函数是任何编程语言的基本构建块，允许我们编写可重用和模块化的代码。在下一章中，我们将深入探讨 Swift 的面向对象编程特性。准备好将你的 Swift 编程技能提升到新的水平吧！

