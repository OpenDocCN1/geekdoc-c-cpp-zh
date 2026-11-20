

你不必显式地编写动画的尾随闭包版本，因为 Swift 自动知道 animations 是最后一个参数，并且它是一个闭包。这使得你的代码更加简洁，因为你不需要跟踪闭合的括号，而且也减少了你需要编写的代码量。此外，在某些情况下，你甚至可以省略括号。如果闭包是函数的唯一参数，你根本不需要包含括号。例如，假设你有一个只接受一个参数的函数，如下所示：

点击此处查看代码图片

```swift
func gimmeAClosure(yumClosures: () -> ()) {
    //some good stuff goes here
}
```

然后当你调用这个函数时，你根本不需要包含括号：

```swift
gimmeAClosure {
    //some closure stuff
}
```

### 注意

这非常方便，但如果你从未读到过可以不带括号调用函数并传入闭包，这可能会让人感到困惑。如果你在查看他人代码时遇到这种语法，你可能会感到有点困惑。

### 总结

在本章中，你学习了闭包的工作原理——它们如何在其上下文中“封装”值。你了解到 Swift 提供了用于编写闭包的特定语法。如果你不习惯所有语法可能性，野外的闭包可能会让人困惑。在本章中，你几乎学习了所有你可能会遇到的内容。

在学习新语言时，你常常会发现自己试图将零散的知识点与已知的其他语言联系起来。在将 Objective-C 转换为 Swift 时（你肯定会经常这么做），你会注意到可以直接用闭包替换块。在替换它们时，你通常有多种语法选择，可以使你的编写更加简洁。

## 7. 创建你自己的语法：下标和高级运算符

Swift 是一种如此强大的语言，以至于它允许你创建自己的全功能新语言。你会听到人们谈论编写函数式 Swift 和编写类似 jQuery 的 Swift。拥有如此灵活性是很棒的。使用 Swift，你可以获取现有语法并将其应用于其他事物。例如，下标允许你为方括号表示法提供功能。你如何使用该方括号表示法取决于你。你可以为枚举、结构体和类提供下标。你可以使用下标来查询类以获取某种信息。

你可能已经从数组和字典中了解了下标。你使用下标通过方括号表示法访问数组的成员（例如，myArray[5] 用于获取数组的第六个元素）。你也在字典中使用方括号表示法通过键访问值。在数组和字典中，此实现都是使用下标编写的。你可以通过查看 Swift 源代码来证明这一点。我马上就会向你展示如何做到这一点。

使用高级运算符，你可以在位和字节级别进行编程。Swift 为你提供基本运算符以及高级运算符——例如按位 AND 运算符，它将两个数字的位组合在一起。

我将下标和高级运算符合并在一个章节中，因为 Swift 允许你编写自己的自定义运算符。这显然都是描述你自己的自定义语言语法的总体计划的一部分。在你的自定义类、结构体和枚举中定义自己的自定义运算符通常很重要。想想你在其他章节中一直在使用的自定义 Car 类。你将如何使用标准 + 运算符将两辆车相加？可以肯定的是：Swift 不知道如何为你将两辆车相加。你必须告诉 Swift 如何做到这一点。要做到这一点，你需要为编写 Swift 定义自己的自定义语法。

### 编写你的第一个下标

要创建下标，你在类、结构体或枚举中使用关键字 `subscript`。基本下标如下所示：

点击此处查看代码图片

```swift
class Hand {
    let fingers = ["thumb","index","middle","ring","pinky"]
    subscript(i:Int) -> String{
        return fingers[i]
    }
}

let hand = Hand()
print("I had to use my \(hand[2]) finger on the way into work today.")
```

在这里，你正在创建一个名为 Hand 的类，它有五个手指。你可以通过索引访问每个手指。在创建 hand 的新实例后，你可以使用 hand[0] 访问拇指。这直接访问 fingers 数组。你可以读取和写入下标。你可以将它们标记为只读或读写。目前，hand/fingers 访问是一个只读属性。要使其可写，你必须像这样告诉 Swift：

点击此处查看代码图片

```swift
class Hand {
    var fingers = ["thumb", "index", "middle", "ring", "pinky"]
    subscript(i:Int) -> String{
        get{
            return fingers[i]
        }
        set{
            fingers[i] = newValue
        }
    }
}
let hand = Hand()
//Not everyone calls it a pinky. Let's rename it to pinkie.
hand[4] = "pinkie"
print("I use my \(hand[4]) when I drink tea.")
```

你通过添加 get 和 set 属性来告诉下标你希望它可读可写。你通过使用 getter 来访问手的手指。你必须为这个下标显式编写 getter，因为你同时也在添加 setter。如果你使属性只读，可以省略 getter，因为它是隐含的。现在有了 setter，你可以重命名手的一个手指。你将小指重命名为 pinkie。现在当你打印句子时，它会说 “I use my pinkie when I drink tea” 而不是 “I use my pinky when I drink tea。” 但你不仅可以使用整数，也不必返回整数。你可以随心所欲地使用这种下标表示法。

让我们看看 Swift 数组的实现以及它如何使用下标来访问数组元素。为此，你可以在 playground 中输入以下内容：

```swift
let a:Array<String> = []
```

这使用更详细的语法声明了一个数组。现在你可以按住键盘上的 Command 键并单击单词 Array。数组的实际实现未包含在源代码中，但你可以看到它声明的骨架。你应该会看到类似这样的内容：

点击此处查看代码图片

```swift
subscript (subRange: Range<Int>) -> Slice<T>
```

这允许你使用范围来访问数组元素。你可以看到范围必须由整数组成。这看起来可能只是一个 getter，不包含 setter。

你可以将下标用于许多事情。但你应该考虑它们的正确用途。例如，你可以使用下标来操作字符串：

点击此处查看代码图片

```swift
class Canadianizer{
    subscript(sentence:String) -> String {
        return sentence + " ay!"
    }
}
```

var canadianizer = Canadianizer()
canadianizer["Today is a good day"] //Today is a good day ay!

在我看来，这不是下标的良好用法。尽管你可以这样使用下标，但你通常使用它们来查找集合、列表或序列中的元素。但你可以按照你认为最合适的方式实现下标。在前面的示例中，你最好为 `canadianizer` 使用一个函数。

字典使用下标来设置和获取特定实例的值。你可以使用下标来设置值，如下所示：

点击此处查看代码图片

```swift
var beethovenByOpus = [67:"Symphony No. 5",
53:"Waldstein",
21:"Symphony No. 1 in C major"]
beethovenByOpus[67]
```

在此示例中，你创建一个字典来按作品号获取贝多芬的一些作品。现在你可以使用下标语法来访问这些作品。在此示例中，`beethovenByOpus[67]` 打印 "Symphony No. 5"。

字典由键/值对组成。在此示例中，键是 67，值是 "Symphony No. 5"。现在字典的类型是 `Int: String`。你可以创建一个字典，因为你确切地知道自己需要什么，但你首先需要了解泛型。掌握泛型后，你可以试一试。目前，你应该知道对于字典，下标既是 getter 也是 setter。你可以让下标处理任何输入类型，并且它们也可以对返回值使用任何类型。但是，你不能使用 `inout` 参数，但你可以使用多个参数来获取任何你想要的值。

以下是为游戏关卡创建多维数组的示例。在此示例中，你使用下标语法从游戏中获取特定块：

点击此处查看代码图片

```swift
class Level {
//[Array<Int>]
var map = [[0,0,0,1,1],
[1,1,1,0,0],
[1,1,1,0,1]]
subscript(row:Int, col:Int) -> Int {
return map[row][col]
}
}
var level1 = Level()
level1[0,4]
```

使用多维数组来存储游戏关卡数据很常见。如果你正在制作基于方块的游戏，也许 0 是可通行的地面，1 是不可通行的墙壁。假设你想要一种简单的方法来获取特定方块。通常，如果你想获取第一行中的第一个方块，你会使用类似这样的东西：

```swift
level1.map[0][0]
```

这工作良好。但你可以通过创建下标直接从关卡中获取行和列，使语法更加优雅：

```swift
level1[0,0]
```

