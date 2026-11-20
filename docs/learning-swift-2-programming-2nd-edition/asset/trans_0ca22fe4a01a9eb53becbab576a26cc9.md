

![](img/52b52307303d327153a75a69627fcdfc_123_0.png)

图 7.5 对两个字节执行按位或运算，结果位于中间

当你使用按位或运算符时，结果全为 1（即 255）。你可以尝试使用如下代码：

```
Click here to view code image
var a:UInt8 = 0b11111010 //250
var b:UInt8 = 0b01010111 //87
a|b //255
```

图 7.6 显示了另一个示例，其中两个输入均为 0，因此结果位也为 0。

![](img/52b52307303d327153a75a69627fcdfc_123_1.png)

图 7.6 比较两个字节的另一个按位或运算

你可以这样写这个比较：

```
Click here to view code image
var a:UInt8 = 0b11010010 //210
var b:UInt8 = 0b01010110 //86
a|b //214
```

## 按位异或

也称为异或运算符，写作 ^，按位异或比较两个输入，当两个输入不同时返回 1（参见图 7.7）。

![](img/52b52307303d327153a75a69627fcdfc_124_0.png)

图 7.7 对两个字节执行按位异或运算（一个在上方，一个在下方）

请注意，在本示例中，只有当输入 1 和输入 2 不同时，比较结果才为 1。匹配的 1（1 和 1）返回 0，匹配的 0（0 和 0）也返回 0。

## 移位

你可以取一个字节的 8 位，将它们全部向左或向右移位。你可以使用按位左移运算符（<<）或按位右移运算符（>>）来实现这一点。请注意图 7.8 中每个移位都在其自己的框内。你本质上是在将一位移到下一个框中。

![](img/52b52307303d327153a75a69627fcdfc_124_1.png)

图 7.8 将位向左移位

你可以这样写代码：

```
var a:UInt8 = 0b01010101 //85
a << 1 //170
```

请注意，这种按位左移的效果是将整数翻倍。另一方面，执行按位右移会将数字减半：

```
var a:UInt8 = 0b01010101 //85
a >> 1 //42
```

请注意，由于你处理的是整数而不是浮点数，因此结果是 42 而不是 42.5。还要注意，如果 1 是最左边的位，这不一定会将其乘以 2。这是因为当第一个 1 移出左侧时，它最终会被丢弃（参见图 7.9）。以下是 1 被丢弃的示例：

单击此处查看代码图像

```
var a:UInt8 = 0b11010101 //213
a << 1 //170
```

![](img/52b52307303d327153a75a69627fcdfc_125_0.png)

图 7.9 移位

任何移出整数位范围的位都会被丢弃。还要注意，当创建新空间时（如图 7.9 所示），会插入一个 0。这种方法称为逻辑移位。

## UInt8、UInt16、UInt32、Int8、Int16、Int32 等等

有符号类型和无符号类型之间存在差异。这与签名无关。当你拥有有符号类型时，它可以是正数或负数。以 Int 开头的类型是有符号的，可以是负数或正数。Swift 在内部如何在 8 位中表示负值？最左边的位表示数字是正还是负。这就是内部表示方式。第一位为 1 表示 Int 为负数，0 表示正数。任何 Int8、Int16、Int32 等类型都使用第一位来表示数字是正还是负。如果 Int8 有 8 位可用，它现在有 7 位用于表示数字，1 位用于表示符号（参见图 7.10）。UInts（无符号整数）不这样做。例如，UInt8 的最大值为 255，Int8 的最大值为 127。最左边的位原本值为 128，因此 255 – 128，剩下 127。

![](img/52b52307303d327153a75a69627fcdfc_125_1.png)

图 7.10 有符号字节：Int8

但是，在代码中，你可以这样用二进制表示 –4：

```
var a:Int8 = -0b100
```

## 值溢出和下溢

如果你试图将太多内容放入无法处理的 Int 中，就会报错。例如，Int32 的最大值为 2,147,483,647。你不需要做数学题来弄清楚这一点。你可以这样弄明白：

单击此处查看代码图像

```
Int32.max // 2,147,483,647
Int32.min // -2,147,483,647
Int16.max // 32,767
// etc...
var a:Int32 = 2_147_483_649 // ERROR: integer literal overflows
```

// 当存储到 'Int32' 时

在这种情况下，Int32 不够大，无法容纳你尝试赋值的数字。它稍微太大了（最大值为 2,147,483,647，而你尝试使用 2,147,483,649），因此会报错。报错并不总是可取或必要的。你可以使用值溢出和值下溢来解决这个问题。当你达到 Int 的最大值并再加 1 时，值溢出会导致 Int 绕回到最小值。让我们看看这个 Int 是如何绕回的：

```
var a:Int32 = 2_147_483_647
a &+ 1 // -2,147,483,648
```

这通常会导致错误，但相反，它会绕回到 Int 的最小值。当你使用值下溢时，情况正好相反。如果你处于 Int 的最小值并减去 1，为了不报错，你必须使用值下溢，如下所示：

```
var a:UInt8 = 0
a &- 1 // 255
```

这通常会抛出错误，但相反，它会绕回到 UInt8 的最大值。我们使用那个 & 符号来表示我们想要值下溢和值溢出。

## 自定义运算符

想想你在这本书中一直在使用的自定义 Car 类。它有一个名称，你可以轻松添加一个价格。如果你想将两辆车相加会发生什么？Swift 不知道如何做到这一点，所以你需要告诉它如何做。你可能希望按名称或价格组合汽车，或者你可能想做其他事情。

你可以重载（即，告诉运算符做其他事情）Swift 中的所有运算符，以便为你的自定义类型执行你期望的操作。

对于自定义 Car 类，你需要告诉 Swift 如何将这两个东西相加。以下是一个完整示例，展示如何定义自己的相等运算符来判断两个“成分”是否相等：

单击此处查看代码图像

```
enum DrinkType:UInt8 {
case Cognac = 1, Bitters, Gin, Dry_Vermouth, Absolut
}
struct Ingredient:Equatable {
var quantity = 0.0
var type:DrinkType = .Cognac
}
func == (a:Ingredient,b:Ingredient) -> Bool {
if a.quantity == b.quantity {
if a.type == b.type {
return true
}
}
return false
}
var someGin = Ingredient(quantity: 2.5, type: .Gin)
var someDryVermouth = Ingredient(quantity: 0.5,type: .Dry_Vermouth)
```

```
var someAbsolut = Ingredient(quantity: 2.5, type: .Absolut)

var dryMartini = [someGin, someDryVermouth]
var absolutGibson = [someAbsolut, someDryVermouth]
var availableDrinks = ["Dry Martini":dryMartini, "Absolute Gibson":"absolutGibson"]

class Drink {
    var contents = [Ingredient]()
    func serve() -> String {
        for (key, value) in availableDrinks {
            if contents == value {
                return "Serving \(key)"
            }
        }
        return "Drink not available."
    }
}

var drink = Drink()
drink.contents.append(someGin)
drink.contents.append(someDryVermouth)
drink.serve()
```

这是一个相当重要的示例，但我要确保你明白为什么必须定义自己的运算符。在这个示例中，你在枚举中定义了一堆饮料成分。你创建了一个 `Ingredient` 结构体，以便可以提供数量和饮料类型。现在，当你将这些数量和饮料类型放在一起时，你无法使用 `==` 来比较它们。试试看。它不会工作，因为你首先需要声明结构体本身是 `Equatable`。这实际上意味着它可以与 `==` 运算符一起用于比较。如果不将结构体标记为可比较（你应该试试），当你尝试比较两个成分时，会收到错误。

当 `Ingredient` 是 `Equatable` 时，你需要定义如何比较两个成分。你真正想要的是确保数量和类型相同。你创建一个全局 `==` 函数来定义比较两个成分时会发生什么。你将其设为全局，因为 Swift 就是这样工作的。别担心：你可以定义任意数量的这些 `==` 函数，只要你比较的不是成分。这会使方法签名不同——并且会使其合法。

现在你可以使用 `Drink` 类创建新饮料，并尝试提供饮料。Swift 可以遍历可用饮料的字典，并比较当前饮料内容，看是否匹配另一种饮料的配方。这个示例只能比较两个成分，因为这是你编写的功能。你也可以为这个结构体创建其他运算符。这样的运算符称为 `binary operators`，因为它们接受两个参数，分别位于运算符的两侧（例如，`a == b`）。你也可以创建 `unary operators`，它们只在一侧操作（例如，`-a` 或 `a++`）。当运算符在左侧时，称为 `prefix unary operator`，在右侧时称为 `postfix unary operator`。你可以为你的 `Ingredient` 类定义这些运算符，以将成分的数量增加 1。以下是编写该函数的方法，你可以将其添加到 `==` 函数下方：

单击此处查看代码图像

