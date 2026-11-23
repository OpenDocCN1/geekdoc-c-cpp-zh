

计算 5 乘以 3 的结果并输出结果的调用也随之更改：

```
Times3CPS(5, x => Console.WriteLine(x));
```

举个稍微复杂一点的例子，这里有一个函数，它使用特殊的 List<T> 类来计算列表中所有元素的和：

```
static int SumRecursive(FCS.Coll.List<int> list) {
    return list.IsEmpty ? 0 :
        list.Head + SumRecursive(list.Tail);
}
```

逻辑与之前的长度计算相同：列表中所有元素的和等于第一个值加上所有剩余值的和，以空列表作为基础用例，其元素和为零。该函数不是尾递归；使用 CPS 的目的是使实现成为尾递归。

要开始 CPS 实现，你可以再次将实现中的 return 语句替换为对延续的调用。问题在于延续的定义。在序列中的任何给定点，“剩余的过程”是什么？如果你的列表是 (1, 2, 3, 4)，你已从左侧开始，现在正在查看元素 2，那么“剩余的过程”就是“将 3 和 4 加到我的当前结果上。” 正确，但在 CPS 使用的模式中没有当前结果。与累加器传递风格不同，没有参数直接表示计算过程的结果。

你拥有的是一个函数，并且从一步到下一步，你可以修改这个函数的行为。怎么做？用一个新函数替换它，这个新函数添加一些逻辑，然后调用旧函数。

想象一下从主程序中对 Sum 函数的第一次调用。类似于 Times3 示例，你应该能够写出对你假设的 CPS 实现的调用，如下所示：

```
var list = new FCS.Coll.List<int>(1, 2, 3, 4, 5);
SumCPS(list, sum => Console.WriteLine(sum));
```

你传入这个第一次调用的延续期望计算的最终结果，以便进一步利用它。在 SumCPS 函数内部，在第一次调用时，你需要对 SumCPS 进行递归调用，并且需要修改参数，就像你之前看到的那样，以使递归趋向于其基础用例。最后，在考虑这些参数修改时，你需要考虑函数的目的，即函数执行的实际任务。

对于列表参数，修改是显而易见的：每次传入列表时，你检查它是否为空，这意味着你已到达基础用例。如果不为空，你通过访问相应属性将其拆分为头部和尾部。对于递归调用，你将 list.Tail 作为新列表传递，从而遍历列表中的元素。

对于延续参数，你有一个函数，它期望计算的最终结果，即 1 + 2 + 3 + 4 + 5 的计算结果。现在你正在处理第一个元素 1，它可通过 list.Head 访问。为了修改延续函数，你需要定义一个新函数，它是链中的一个逻辑步骤。如果你现有的函数期望 1 + 2 + 3 + 4 + 5 的结果，而你当前正在查看值 1，那么这个逻辑步骤就是创建一个函数，它期望 2 + 3 + 4 + 5 的结果，加上你当前拥有的 1，并将最终结果传入“旧”延续。下面是这样的函数：

```
x => oldContinuation(x + list.Head)
```

新 SumCPS 函数的完整实现如下：

```
static void SumCPS(FCS.Coll.List<int> list, Action<int> cont) {
    if (list.IsEmpty)
        cont(0);
    else
        SumCPS(list.Tail, x => cont(x + list.Head));
}
```

此实现是尾递归的，因为递归调用是函数中发生的最后一件事。

查看示例场景中的调用序列很有帮助。为了简洁起见，假设你传入一个短列表：

```
var list = new FCS.Coll.List<int>(1, 2, 3);
SumCPS(list, sum => Console.WriteLine(sum));
```

- 调用 1: SumCPS((1,2,3), x->Output(x))
- 调用 2: SumCPS((2,3), x->Output((x+1)))
- 调用 3: SumCPS((3), x->Output((x+1)+2))
- 调用 4: SumCPS((), x->Output(((x+1)+2)+3))
- 调用 4: Output(((x+1)+2)+3)，其中 x = 0
- 结果：6 写入控制台

基于这个示例，做一些修改很简单。首先，如果该函数有返回值，以 C# 的常规样式调用它会更方便。下面是必要的更改：

```
static int SumCPS(FCS.Coll.List<int> list, Func<int, int> cont) {
    return list.IsEmpty ?
        cont(0) :
        SumCPS(list.Tail, x => cont(x + list.Head));
}
```

在这个层面上，SumCPS 函数本身和延续函数都已被赋予返回类型，因此整体计算的值最终作为对函数的第一次外部调用的结果返回。在初始调用中，这意味着你也必须更改传入的延续，因此调用如下所示：

```
int sum = SumCPS(list, x => x);
```

在递归过程中构建的延续链中的最后一个函数只是返回该值。

最后的修改是创建一个包装函数，类似于累加器传递风格中的示例。这向外部调用者隐藏了实现细节，使用嵌套函数进行 CPS 递归。

```
static int SumCPS(FCS.Coll.List<int> list) {
    Func<FCS.Coll.List<int>, Func<int, int>, int> recursor = null;
    recursor = (list, cont) =>
    {
        list.IsEmpty ?
        cont(0) :
        recursor(list.Tail, x => cont(x + list.Head));
        return recursor(list, x => x);
    }
}
```

## 间接递归

到目前为止，所有递归示例都有一个共同点：只有一个涉及自身调用的函数，这称为直接递归。还有间接递归，其中几个函数相互依赖。例如，函数 A 调用函数 B，函数 B 调用函数 C。如果函数 C 在任何情况下都会调用回函数 A，这就是间接递归的一个案例。

间接递归的一种简单情况称为互递归。它只涉及两个相互依赖的函数。在现实中，依赖背后的逻辑可能相当复杂。尽管如此，这里有一个涉及奇数和偶数的示例：

```
static bool IsOdd(int number) {
    return number == 0 ? false : IsEven(Math.Abs(number) - 1);
}
static bool IsEven(int number) {
    return number == 0 ? true : IsOdd(Math.Abs(number) - 1);
}
```

如你所见，奇数整数的定义是这样的：如果数字是零，那么已知该数字不是奇数。否则，如果它前面的数字是偶数，则该数字是奇数。偶数的定义正好相反：已知零是偶数，否则，如果它前面的数字是奇数，则该数字是偶数。

两个函数 IsOdd 和 IsEven 相互依赖；因此它们被称为互递归。示例场景中还有两个不同的基础用例，分别在两个函数中检查。显然，这可能变得相当复杂——如果你使用这种方法编写代码，不要忘记提供简洁清晰实现的总体思路！

涉及超过两个函数的间接递归案例很容易找到。考虑这段 XML 代码：

```
<?xml version="1.0" encoding="utf-8" ?>
<form>
<group>
<label>Enter your login information.</label>
<group>
<label>Name</label>
</edit />
</group>
<group>
<label>Password</label>
</edit />
</group>
<group>
<checkbox>Remember me</checkbox>
</group>
<group>
<button>OK</button>
<button>Cancel</button>
</group>
</form>
```

这是一段 UI 的表示形式——一个带有几个 UI 元素的表单，使用 group 元素将它们分组。完整的代码表示一个登录对话框。关键点在于结构：组可以包含其他元素，而它们本身也是元素，因此可以包含在其他组中。这是可以存储在递归数据结构中的数据示例。下面是几个表示 XML 代码中这种结构的类：

```
public class Element { }
public class ContentElement : Element {
    public string Content { get; set; }
}
public class Group : Element {
    public List<Element> Elements { get; set; }
}
public class Form : Group { }
public class Label : ContentElement { }
public class Checkbox : ContentElement { }
public class Button : ContentElement { }
public class Edit : ContentElement { }
```

递归发生在 Group 类中，它具有一个 Elements 集合，这些元素又可以是组。从文件读取 XML 并将其解析为类实例层次结构以表示内容的代码如下：

```
static void ReadUI() {
    XmlDocument doc = new XmlDocument();
    doc.Load("ui.xml");
    var elementTree = BuildElementTree(doc.DocumentElement);
}

static Element BuildElementTree(XmlNode xmlNode) {
    switch (xmlNode.Name) {
    case "form":
        return BuildForm(xmlNode);
    case "group":
        return BuildGroup(xmlNode);
    case "label":
```

