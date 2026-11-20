

```swift
return "short"
} else {
return "medium"
}
}
set (newHeightDescription) {
if newHeightDescription == "short" {
heightInInches = 50
} else if newHeightDescription == "tall" {
heightInInches = 92
} else if newHeightDescription == "medium" {
heightInInches = 60
}
}
}
```

```swift
var human = Human()
print(human.heightDescription)
human.heightDescription = "short"
print(human.heightInInches)
```

现在你可以使用 String 来以英寸设置人的身高。你现在可以对该计算属性使用等号。你可以通过 `heightDescription` 看到这一点，你使用等号将身高描述设置为 `String`，进而以英寸设置人的身高。虽然这不是设置人身高最准确的方法，但在你即时创建人物并想要创建 100 个高个子的游戏中可能会有帮助。与其硬编码他们的身高，不如直接将它们设置为 "tall"。

在下一个示例中，你从传入的参数设置身高：`newHeightDescription`。这是可选的，因为你可以重写此示例并只使用默认参数 `newValue`。在这里，你只重写前面示例的 setter 部分，以使用名为 `newValue` 的参数，而不是自己提供一个命名参数：

点击此处查看代码图像

```swift
set {
if newValue == "short" {
heightInInches = 50
} else if newValue == "tall" {
heightInInches = 92
} else if newValue == "medium" {
heightInInches = 60
}
}
```

请注意，这里不需要声明变量。相反，你使用一个名为 `newValue` 的变量，它在所有 setter 中都可用。许多带有 getter 和 setter 的语言对 setter 使用相同的变量名 `newValue` 或 `value` 或类似名称。

请注意，你不能直接创建只读存储属性。这里有个创建只读存储属性的小技巧：创建一个私有存储属性和一个只读计算属性，你就拥有了一个只读存储属性。以下是一个只读存储属性的示例：

```swift
class Human {
    private var _name = "Skip"
    var name: String {
        get {
            return _name
        }
    }
}

var human = Human()
print(human.name)
human.name = "Jack"
```

现在你有一个正在存储的属性，并且已将其设为只读。你使用下划线来表示私有变量，但这只是出于美观考虑，以便你可以两次使用变量名 `name`。这告诉读者这些是同一个变量。

## `lazy` 变量

在我们关于属性的小讨论中，最后一个主题是 `lazy` 变量。实际上，`lazy` 非常实用。你使用它来创建一个在实际使用之前不会被求值的变量。你可以使用关键字 `lazy` 来声明此变量。这种类型的变量在你无法在初始化后立即获得该属性的初始值时非常有用。与其抛出错误，不如直接告诉 Swift 你在需要时会有值，但你现在还没有。以下是使用 `lazy` 关键字的示例，你在初始化时没有它，但在需要时会准备好（它在首次访问时运行一次）：

点击此处查看代码图像

```swift
class Namer {
    var name: String {
        get {
            //url request for name
            return "Jack"
        }
    }
}
```

```swift
class Human {
    lazy var namer: Namer = Namer()
}

var human = Human() // Namer hasn't been initialized yet
print(human.namer.name) // Now namer has been initialized
```

在此示例中，`Namer` 类的 `name` 属性在初始化时可能尚未准备好。Swift 可以接受这种情况，只要你使用 `lazy` 关键字告知 Swift 暂时不要尝试从 `name` 类获取值。

现在回到关于协议的常规节目。

在本节中，你将为任何动物的创建制定一个协议，并将其命名为 Animizable。此协议将确保任何人创建动物时，它都会具有适当的属性和方法。很多时候，协议的名称以 able 结尾。以下是你通常会遇到的一些 Swift 标准协议：

- **Equatable**: 你必须重载 == 运算符。这允许你测试你的类型是否相等。
- **Comparable**: 你必须重载 <、>、<= 和 >= 运算符，这将允许你比较你的自定义类型。
- **Printable**: 你必须声明一个名为 description 的 String 类型属性，它将提供基于 String 的类型表示。

## 方法

你可以使用协议来声明方法要求。在这种情况下，采用该协议的实现必须使用协议中列出的方法才能符合它。以下是使用你新的 Animizable 协议的此情况示例：

点击此处查看代码图像

```swift
enum Food:String {
    case Meat = "meat"
    case Veggies = "veggies"
    case Other = "something else"
}

protocol Animizable {
    var type:String { get }
    func eat(quantityInPounds:Double, what:Food)
}

class Animal:Animizable {
    var type = ""
    func eat(quantityInPounds:Double, what:Food) {
        print("I am \(type) and I am eating \(quantityInPounds) pounds of \(what.rawValue).")
    }
}

var human = Animal()
human.type = "human"
human.eat(2, what: .Meat)
```

在这里，你正在创建一个 Animizable 协议，它要求你添加一个名为 type 的属性和一个名为 eat 的方法。方法的实现必须具有与协议中方法定义相同的参数。如果你希望 Animizable 具有一个类型方法，你需要在协议中编写它。你可以更新 Animizable 协议，以要求一个名为 lbsToKg 的类型方法作为便利方法，用于将磅转换为千克。你可以按如下方式更新代码：

点击此处查看代码图像

```swift
protocol Animizable {
    var type:String { get }
    static func lbsToKg(lbs:Double) -> Double
    func eat(quantityInPounds:Double, what:Food)
}
```

```swift
class Animal:Animizable {
    var type = ""
    static func lbsToKg(lbs:Double) -> Double {
        return lbs * 0.453592
    }
    func eat(quantityInPounds:Double, what:Food){
        print("I am \(type) and I am eating \(quantityInPounds) pounds of \(what.rawValue).")
    }
}
```

现在协议要求一个类型方法。创建 Animal 类时，你必须实现此方法。

这也适用于 mutating 方法：如果你希望一个函数是 mutating 的，你必须在协议中声明它。该协议的实现随后必须创建一个 mutating 方法。mutating 仅用于枚举和结构体。如果你使用类来实现要求 mutating 方法的协议，则不需要编写 mutating 关键字。

## 委托

委托是协议最强大的特性之一。委托并非 Swift 或 Objective-C 特有。它是一种设计模式，是在特定上下文中解决常见问题的可重用解决方案。我的一位朋友在自己都不知道的情况下，最好地描述了委托。他说：“协议难道不允许你向任何实现该协议的人发送消息吗？”差不多。如果你创建一个新的 iOS 项目，你最可能首先看到的是 AppDelegate，它会在某些事情发生时通知你。例如，在 AppDelegate 中有一个名为 applicationWillTerminate 的方法。当应用程序即将关闭时，会调用此方法。之所以可以调用它，是因为它采用了 UIApplicationDelegate。让我们看看委托设计模式是如何工作的。

假设你创建一个名为 Humanizable 的协议，其中会发生作用于 Human（采用 Humanizable）的事情，并且你想通知其他人这些事情：

点击此处查看代码图像

```swift
protocol Humanizable {
    var name:String { get set }
    func eat(quantity:Int)
    func play(game:String)
    func sleep()
}
```

你现在有一个可以被任何 Human 采用的协议。然后你创建一个 HumanizableDelegate 协议，可以采用它以便接收 Human 的更改更新。每个函数都将获得正在进行更新的 Human 实例：

