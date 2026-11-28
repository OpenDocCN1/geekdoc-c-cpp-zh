

以下构造可用于初始化嵌入的 Point 实例，而无需分配新实例：

```
Rectangle r = new Rectangle {
    P1 = { X = 0, Y = 1 },
    P2 = { X = 2, Y = 3 }
};
```

这与以下代码效果相同：

```
Rectangle r = new Rectangle();
r.P1.X = 0;
r.P1.Y = 1;
r.P2.X = 2;
r.P2.Y = 3;
Rectangle r = r;
```

## 7.6.10.3 集合初始化器

集合初始化器指定集合的元素。

```
collection-initializer:
    { element-initializer-list }
    { element-initializer-list , }

element-initializer-list:
    element-initializer
    element-initializer-list , element-initializer

element-initializer:
    non-assignment-expression
    { expression-list }

expression-list:
    expression
    expression-list , expression
```

集合初始化器由一系列元素初始化器组成，用 { 和 } 标记括起来，并用逗号分隔。每个元素初始化器指定要添加到正在初始化的集合对象的一个元素，并由用 { 和 } 标记括起来并用逗号分隔的表达式列表组成。单表达式元素初始化器可以不带大括号编写，但此时不能是赋值表达式，以避免与成员初始化器产生歧义。non-assignment-expression 产生式在 §7.18 中定义。

以下是包含集合初始化器的对象创建表达式示例：

```
List<int> digits = new List<int> { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```

应用集合初始化器的集合对象必须是实现 `System.Collections.IEnumerable` 的类型，否则会发生编译时错误。对于按顺序指定的每个元素，集合初始化器都会在目标对象上调用一个 `Add` 方法，并将元素初始化器的表达式列表作为参数列表，对每次调用应用正常的重载解析。因此，集合对象必须为每个元素初始化器包含一个适用的 `Add` 方法。

> **ERIC LIPPERT**  此处的规则有点奇怪：只有当对象实现 `IEnumerable` 并具有 `Add` 方法时，集合初始化器才有效。请注意，我们在集合初始化器中从不调用 `IEnumerable` 的任何方法！那么为什么我们要要求它呢？C# 设计团队对现有对象进行了调查，并做出了以下发现。首先，几乎所有具有 `Add` 方法的对象要么是集合，要么正在实现某种算术运算。我们明确不希望这种设计成为算术运算的语法糖——仅用于集合创建。其次，在这些集合对象中，没有一个所有对象都实现的带有 `Add` 方法的通用接口。第三，所有集合都实现了 `IEnumerable`，但没有任何算术对象实现。出于所有这些原因，我们决定使用 `IEnumerable` 的存在加上一个 `Add` 方法作为判断集合初始化器是否有效的试金石。

以下类表示带有姓名和电话号码列表的联系人：

```
public class Contact
{
    string name;
    List<string> phoneNumbers = new List<string>();
    public string Name { get { return name; } set { name = value; } }
    public List<string> PhoneNumbers { get { return phoneNumbers; } }
}
```

可以按如下方式创建和初始化 `List<Contact>`：

```
var contacts = new List<Contact> {
    new Contact {
        Name = "Chris Smith",
        PhoneNumbers = { "286-555-0101", "425-882-8080" } },
    new Contact {
        Name = "Bob Harris",
        PhoneNumbers = { "650-555-0199" } }
};
```

这与以下代码效果相同：

```
var __clist = new List<Contact>();
    Contact __c1 = new Contact();
    __c1.Name = "Chris Smith";
    __c1.PhoneNumbers.Add("286-555-0101");
    __c1.PhoneNumbers.Add("425-882-8080");
    __clist.Add(__c1);
    Contact __c2 = new Contact();
    __c2.Name = "Bob Harris";
    __c2.PhoneNumbers.Add("650-555-0199");
    __clist.Add(__c2);
var contacts = __clist;
```

其中 `__clist`、`__c1` 和 `__c2` 是临时变量，除此之外不可见且不可访问。

## 7.6.10.4 *数组创建表达式*

*数组创建表达式* 用于创建 *数组类型* 的新实例。

```
array-creation-expression:
    new non-array-type [ expression-list ] rank-specifiers opt array-initializer opt
    new array-type array-initializer
    new rank-specifier array-initializer
```

第一种形式的数组创建表达式分配一个数组实例，其类型是从表达式列表中删除每个单独表达式后得到的类型。例如，数组创建表达式 `new int[10, 20]` 生成类型为 `int[,]` 的数组实例，而数组创建表达式 `new int[10][,]` 生成类型为 `int[, ,]` 的数组。表达式列表中的每个表达式必须是 *int*、*uint*、*long* 或 *ulong* 类型，或可隐式转换为其中一种或多种类型。每个表达式的值决定新分配数组实例中相应维度的长度。由于数组维度的长度必须为非负数，因此在表达式列表中带有负值的 *常量表达式* 是编译时错误。

除非在不安全上下文（§18.1）中，否则数组的布局未指定。

如果第一种形式的数组创建表达式包含数组初始化器，则表达式列表中的每个表达式必须是常量，并且表达式列表指定的秩和维度长度必须与数组初始化器的相匹配。

在第二种或第三种形式的数组创建表达式中，指定的数组类型或秩说明符的秩必须与数组初始化器的相匹配。各个维度长度是从数组初始化器中每个相应嵌套级别的元素数量推断出来的。因此，表达式

```
new int[,] {{0, 1}, {2, 3}, {4, 5}}
```

完全对应于

```
new int[3, 2] {{0, 1}, {2, 3}, {4, 5}}
```

第三种形式的数组创建表达式称为 *隐式类型数组创建表达式*。它与第二种形式类似，区别在于数组的元素类型没有显式给出，而是确定为数组初始化器中表达式集合的最佳公共类型（§7.5.2.14）。对于多维数组——即 *秩说明符* 包含至少一个逗号的数组——此集合包含嵌套 *数组初始化器* 中找到的所有 *表达式*。

数组初始化器在 §12.6 中有进一步描述。

对数组创建表达式求值的结果被分类为一个值——即指向新分配数组实例的引用。数组创建表达式的运行时处理包括以下步骤：

- 按从左到右的顺序求值 *表达式列表* 中的维度长度表达式。对每个表达式求值后，执行隐式转换（§6.1）到以下类型之一：int, uint, long, ulong。选择列表中第一个存在隐式转换的类型。如果表达式求值或随后的隐式转换导致异常，则不再求值后续表达式，也不执行后续步骤。

- 验证计算得到的维度长度值。如果一个或多个值小于零，则抛出 System.OverflowException 且不再执行后续步骤。

- 分配具有给定维度长度的数组实例。如果没有足够内存来分配新实例，则抛出 System.OutOfMemoryException 且不再执行后续步骤。

- 将新数组实例的所有元素初始化为其默认值（§5.2）。

- 如果数组创建表达式包含数组初始化器，则对数组初始化器中的每个表达式求值并将其分配给相应的数组元素。求值和赋值按照表达式在数组初始化器中编写的顺序执行——换句话说，元素按递增索引顺序初始化，最右侧的维度首先递增。如果给定表达式的求值或随后对相应数组元素的赋值导致异常，则不再初始化后续元素（因此其余元素将保持默认值）。

