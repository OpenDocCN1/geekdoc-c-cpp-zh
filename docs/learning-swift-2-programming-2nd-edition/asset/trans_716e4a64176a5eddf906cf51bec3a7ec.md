

请注意，T 可以是结构体、枚举、类或协议——只要它属于类型范畴即可。

## 让我们改进列表，使其更加实用：

点击此处查看代码图片

```
class List<T:Equatable> {
    var items = [T]()
    func add(allItems:T...){
        items += allItems
    }

    func deDup() {
        var uniques = [T]()
        for t in items {
            if uniques.indexOf(t) == nil {
                uniques.append(t)
            }
        }
        items = uniques
    }

    func indexOf(item:T) -> Int {
        for (index,t) in items.enumerate() {
            if t == item {
                return index
            }
        }
        return -1
    }

    var count:Int {
        return items.count
    }
    subscript(i: Int) -> T {
        return items[i]
    }
}

var l = List<Int>()
l.add(1,2,3,4,5,4,4,4,5,6,7,7)
l.deDup()
print(l.indexOf(10))
print(l.count)
```

这个版本的 List 有很多变化。首先，你将此 List 的类型声明为 T:Equatable。这意味着你使用的任何类型都必须采用 Equatable 协议。你只能使用实现 Equatable 的类型，才能实现 JavaScript 风格的 indexOf 函数，因为它需要匹配类型。尽管 Swift 现在有 indexOf 方法，但我们的方法在找不到项目时返回 -1，而不是 nil。这个示例仅供娱乐。要查找匹配项，你需要使用 ==。只有采用 Equatable 的类型才能使用 ==。

你通过使用 Swift 的 enumerate 函数来遍历数组并同时获取索引，从而实现了 indexOf。代码会将你要查找的项目与数组中的当前项目进行比较。如果找不到该项目，它将返回 -1。如果找到匹配项，它将返回找到该项目的索引。之所以能够实现这一点，是因为你可以比较两个对象的相等性。要使其正常工作，这两个对象必须是 Equatable。这就是为什么此 List 必须使用 Equatable 的泛型类型。至此，你的 JavaScript 风格 indexOf 函数的实现就完成了。干得好！

你还创建了一个 deDup 函数，用于删除数组中的所有重复项。deDup 的工作原理是创建一个新数组，先检查项目是否存在，然后将所有唯一项目推入该数组，这里使用了 Swift 的 find 函数。

你还为 add 方法添加了一些新功能。add 方法现在接受任意数量的参数并将它们添加到列表中——这是一次重大改进。

## 协议的泛型

协议可以创建/定义称为关联类型的泛型类型。你有时可能希望创建一个协议，该协议使用的类型将在创建对象时决定。本章前面，你创建了一个具有几个实用方法和属性的 List。现在你将创建一个协议来描述一些功能。因此，这里你将创建一个 Bucket 协议，用于描述向 List 添加功能，以便你可以添加任意数量的元素——并删除它们。你还将创建一个 Uniquable 协议，用于描述 deDup 功能。以下是这两个协议及其在 List 中的实现声明：

点击此处查看代码图片

```
protocol Bucket {
	typealias SomeItem
	var count:Int { get }
	var items:[SomeItem] { get set }
	func add(allItems:SomeItem...)
	func indexOf(item:SomeItem) -> Int
	subscript(i:Int) -> SomeItem { get }
}

protocol Uniquable {
	func deDup()
}

class List<T:Equatable>:Bucket, Uniquable {
```

List 现在声明采用两个协议：Bucket 和 Uniquable。对于 Bucket 协议，请注意你为 SomeItem 声明了一个 typealias。你目前不知道 SomeItem 的类型，但在创建 List 时，SomeItem 将与 T 具有相同的类型。你声明 add 方法接受 SomeItem 类型。你还声明 indexOf 接受 SomeItem 类型。请注意，你不需要为 Uniquable 协议声明 SomeItem，因为 deDup 功能在其方法签名中不需要它即可运行。List 类已经实现了这两个协议。在创建协议时，你可以在任何需要声明类、结构体或枚举中使用的泛型类型的地方使用这个 SomeItem 的 typealias（你可以随意命名它）。

要符合 Bucket 协议，你需要实现以下内容：

- 一个 count 属性
- 一个 add 方法，接受名为 allItems 的 SomeItem 类型可变参数，以便你可以添加任意数量的项目
- 一个 indexOf 方法，接受名为 item 的 SomeItem 类型参数并返回一个 Int（这样你可以使用 indexOf 查看特定项目是否存在于 List 中）
- 一个下标，以便你可以直接访问 List 的成员，并返回 SomeItem 类型

要符合 `Uniquable` 协议，你只需要实现一个方法 `deDup`，该方法不接受参数且不返回任何值。因为此方法在其签名中不使用泛型类型，所以你不需要为它声明 `SomeItem` 的 `typealias`。

`List` 类已经为这些要求提供了实现，因此你在这里也没问题。

### where 子句

如果你想为 `List` 集合提供一把额外的“瑞士军刀”，可以编写几个对 `List` 执行某些有用操作的函数。你会对函数的参数有非常严格的标准，甚至比协议更严格。`where` 子句登场了！你可以指定参数在传入前必须满足某些条件。你可以把它想象成夜总会门口的保镖。假设你正在比较两个 `List`。你想确保传入的两个 `List` 都符合 `List` 的标准。你可以创建一个函数，将所有传入的 `List` 合并并一次性对它们进行 `deDup`，最终得到一个包含所有唯一值的列表：

点击此处查看代码图片

```
protocol Bucket {
    typealias SomeItem
    var count:Int { get }
    var items:[SomeItem] { get set }
    func add(allItems:SomeItem...)
    func add(allItems:[SomeItem])
    func indexOf(item:SomeItem) -> Int
    subscript(i:Int) -> SomeItem { get }
}
```

Swift 数组目前没有但我非常希望它们拥有一项功能。这项功能——将数组传递给可变参数——在其他语言中通常被称为 splat 运算符。你可以自己实现此功能。实现如下：

点击此处查看代码图片

```
class List<T:Equatable>:Bucket, Uniquable {
    var items = [T]();
    func add(allItems:T...){
        items += allItems
    }
}
```

```
func add(allItems:[T]) {
    items += allItems
}
```

现在你可以创建新的 `combineUnique` 函数了。该函数将合并两个数组，然后删除重复项。仔细观察传入此函数的 `types` 非常重要。这就是为什么你需要在这里实现 `where` 子句。你需要如下内容：

点击此处查看代码图片

```
func combineUnique<L1:Bucket, L2:Bucket
where L1.SomeItem == L2.SomeItem, L1:Uniquable>(list1:L1,list2:L2) -> L1
{
    list1.add(list2.items)
    list1.deDup()
    return list1
}
```

看看这个内容丰富的 `where` 子句。这里发生了什么：

- 首先是声明两个泛型类型的尖括号：

```
<L1:Bucket, L2:Bucket
```

这表示你将在此函数中使用两个不同的泛型类型，并且两者都必须采用 `Bucket` 协议。

- `where` 子句比较 L1 和 L2 的 `typealias`：

```
where L1.SomeItem == L2.SomeItem
```

这意味着 `L1` 和 `L2` 中的项目必须相同。它们可以是你想要的任何类型，但必须是相同的类型。它们可以都是 `Int`，也可以都是 `String`，或者你想要的任何类型，只要它们是相同的类型即可。

- 逗号表示还必须满足一个条件。你想确保 `L1` 采用 `Uniquable` 协议：

```
L1:Uniquable
```

你需要这样做，因为在将 `list2` 的项目添加到第一个列表后，你需要对其进行 `deDup`。

因此，`where` 子句必须满足以下条件：`list1` 和 `list2` 的类型必须采用 `Bucket` 协议，_且_ `list1` 和 `list2` 中包含的项目必须是相同的类型，_且_ `list1` 必须采用 `Uniquable` 协议。

提供如此严格的 `where` 子句意味着实际代码（实现）非常简短。你抽象掉了一些脏活累活，并将其交给了 `Bucket` 协议的实现。你不需要编写合并数组的代码或删除重复项的代码。你只需要编写删除重复元素的两行代码，就完成了。你知道此方法会起作用，因为有严格的 `where` 子句。你为该方法提供了严格的准则，这样一来，使用此代码的开发者将会受到

