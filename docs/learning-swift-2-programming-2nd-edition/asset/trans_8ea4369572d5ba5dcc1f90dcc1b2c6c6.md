

之所以返回一个 Bool，是因为它在比较两个东西。这是一个极其灵活的闭包，因为它没有声明任何类型。如果你的数组包含 Ints、Doubles、Floats 或你自己的自定义类型，那么这个闭包仍然可以正常工作。

## 对自定义 Car 类进行排序

要对自定义类进行排序，你需要让该类遵循两个协议：Comparable 和 Equatable。下面是如何定义一个仅包含 name 属性的简短 Car 类：

点击此处查看代码图片

```swift
class Car:Comparable,Equatable {
    var name:String
    init(name:String) {
        self.name = name
    }
}
```

要实现 Comparable 和 Equatable，你必须教 Swift 如何比较两辆车。因为汽车的名称是 String，所以你可以使用名称。你需要编写定义 <、>、<=、>= 和 == 符号的全局函数。需要注意的是，你不应该在 Car 类中编写这些函数；相反，你应该在全局编写它们。下面是一个示例：

点击此处查看代码图片

```swift
func ==(lhs: Car, rhs: Car) -> Bool{
    return lhs.name == rhs.name
}
func <=(lhs: Car, rhs: Car) -> Bool{
    return lhs.name <= rhs.name
}
func >=(lhs: Car, rhs: Car) -> Bool{
    return lhs.name >= rhs.name
}
func >(lhs: Car, rhs: Car) -> Bool{
    return lhs.name > rhs.name
}
func <(lhs: Car, rhs: Car) -> Bool {
    return lhs.name < rhs.name
}
```

在这里，你使用函数所代表的符号来命名这些函数。请注意，你可以重新定义这些函数来比较其他类。

最后，你可以创建一个 cars 数组并对其进行排序，如下所示：

点击此处查看代码图片

```swift
var cars = [Car(name:"Ford"),Car(name:"Mercedes")]
cars.sort({$0 < $1})
print(cars)
```

在这里，你在 cars 数组中创建两辆车。然后你对数组进行排序，它使用比较函数来比较这两辆车。如果你需要比较其他类型的类，可以重写 > 和 < 函数以适应这些其他类型。请记住，只要方法在某些方面有所不同，你就可以拥有同名的两个函数。这正是允许创建多个小于函数的原因。还要注意，你可以在协议或基类上创建比较函数。这将使你能够使用相同的比较来比较多个类。这对每个人都是双赢的。这是我们迄今为止最短的闭包：

```swift
names = names.sort(<)
```

好吧，现在这很令人印象深刻。我认为这是重构的极致。

## 闭包是引用类型

第 4 章“构建代码：枚举、结构体和类”讨论了引用类型和值类型。它讨论了在传递时，事物是被复制还是被引用的区别。如果你仔细想一想，闭包作为引用类型而不是值类型是非常合理的。闭包会捕获其上下文中的值。如果闭包在每次传递时都被复制，它将失去可以访问的上下文。换句话说，它将失去对那些局部变量的访问权限。下面是一个示例：

点击此处查看代码图片

```swift
func increment(n:Int)-> ()->Int {
    var i = 0
    let incrementByN = {
        () -> Int in
        i += n
        return i
    }
    return incrementByN
}

var inner = increment(4)
inner() //4
inner() //8
inner() //12
```

这个示例稍微有些不同。最终，你使用持有对 i 和 incrementByN 引用的内部闭包，将该局部变量 i 增加 4。主要观点是，内部闭包在函数返回后仍持有对该局部变量的引用，并且你使用的闭包是按引用传递的，这使得数字每次都会递增。

## 自动引用计数

现在是谈论自动引用计数（简称 ARC）的好时机。如果你是 Objective-C 程序员，你对 ARC 了如指掌。如果你是最早的 iPhone 程序员之一，你知道过去不得不自己进行引用计数。你会很高兴地知道，在大多数情况下，你可以让 Swift 来处理内存管理。

当你创建类的实例时，这些类是以引用形式存在的。当这些实例不再需要时，Swift 会为你清理它们。

ARC 的工作原理是跟踪你创建的类实例以及这些实例被引用的位置。每次你创建一个新的类实例时，ARC 都会找到一些可用的空闲内存来放置新实例。你不需要担心这是如何工作的；只需知道它有效即可。（当然，如果你想深入了解，这些细节是可用的；访问 https://developer.apple.com/library/ios/documentation/swift/conceptual/swift_programmin:

当你不再需要该类的实例时，ARC 会收回它给你的内存并释放你的实例。如果 Swift 不够聪明，意外释放了你仍在使用的实例，那么你将无法再访问你的类及其所有属性。

要告诉 Swift “我在使用这个；不要释放它”，你需要将该类引用赋值给变量或常量。当你这样做时，你正在创建一个强引用。Swift 不会释放与你的类实例关联的内存，因为你说你需要它。想象一下《泰坦尼克号》中的 Rose，她说她“永不放手”。嗯，这是个不好的例子，因为最终 Rose 还是放手了。但实际上这是个好例子，因为 Rose 只有在确定 Jack 已经死去并消失后才放手。只要强引用仍然存在，Swift 就不会允许释放它。你可以通过将其赋值为 nil 来释放该实例。请看下面的示例，使用前面的 Car 类：

点击此处查看代码图片

```swift
var c1:Car? = Car(name: "Ford")
```

在这里，你创建一个 Car 类的新实例。ARC 为 Car 的新实例分配一些内存。你有一个已分配的 Car 类实例；让我们再多次引用 c1：

```swift
var c2 = c1
var c3 = c2
```

现在你有三个指向同一个 Car 类实例的引用。但这些并非普通引用；它们是三个强引用。为了让 Swift 释放 Car 的单个实例，你需要将这三个引用都赋值为 nil。如果你将其中两个赋值为 nil，该实例将保留在内存中，因为它仍在使用。

你可以将 c1 和 c2 赋值为 nil：

```swift
c1 = nil
c2 = nil
```

你现在仍有一个 Car 类的引用在外部。ARC 正在计数这个 Car 类实例，因此它仍保留在内存中。你可以将 c3 赋值为 nil，以完全移除对该 car 实例的所有引用：

```swift
c3 = nil
```

现在 Car 的单个实例被释放了，因为所有三个引用都已通过赋值为 nil 而取消引用。顺便说一句，如果你创建一个可选属性，该属性会初始化为 nil，而不是任何类的实例。你可以稍微重写 Car 类，并添加一个新的 Driver 类：

```swift
class Driver {
    var car:Car?
}
class Car {
    var name:String
    var driver:Driver?
    init(name:String) {
        self.name = name
    }
}
```

当你创建一个新的 Car 实例时，driver 会被创建并设置为 nil。

## 强引用循环

让 ARC 自行运作，你基本上可以坐下来放松，因为 ARC 会在需要时分配和释放内存。然而，存在你在两个类之间创建永久绑定的情况。考虑新的 Car 和 Driver 类。请注意，当你创建新的 Driver 和新的 Car 时，你的 driver 的 car 将是 nil，而你的 car 的 driver 也将是 nil。当我创建新的 car 和 driver 时，你可以明白我的意思：

```swift
var car = Car(name: "Ford")
var driver = Driver()
```

现在你有一个新的 car 和新的 driver，它们已被 ARC 引用计数。driver 的 car 是 nil，而 car 的 driver 也是 nil。现在你可以将 car 的 driver 赋值为 driver，并将 driver 的 car 赋值为 car：

```swift
car.driver = driver
driver.car = car
```

你现在在这两个实例之间创建了一个永久的强引用，这永远无法解决。如果你将 car 设置为 nil 并将 driver 设置为 nil，两者都永远不会被释放。你可以通过使用特殊的 deinit 函数来判断。当类被反初始化时，会调用此函数。你可以将它添加到 Car 和 Driver 类中。要查看 deinit 的实际效果，你必须在项目中运行代码，而不是在 playground 中。你可以启动一个新的游戏项目，并直接在 ViewController.swift 中创建 Car 和 Driver 类。然后在 viewDidLoad 中，你可以初始化和反初始化你的 car 和 driver 类：

点击此处查看代码图片

```swift
class Car {
    var driver:Driver?
    init() {
        print ("INITTING Car")
    }
    deinit {
        print ("DEINITTING Car")
    }
}
class Driver {
    var car:Car?
    init() {
        print ("INITTING Driver")
    }
    deinit {
        print ("DEINITTING Driver")
    }
}
```

现在在你的 viewDidLoad 函数中，你可以通过创建一个可选 car 然后将其设置为 nil 来测试 init 和 deinit。当你创建 car 时，init 方法

