

## 添加元素

如果你使用的是 Java 1.5 或更高版本，还可以指定数组列表允许包含的元素类型。此语句创建一个保存 String 对象的数组列表：

```
ArrayList<String> signs = new ArrayList<String>();
```

在声明数组列表时指定类型的优点是，如果你随后尝试向列表中添加错误类型的对象，编译器会报错。（此功能称为泛型，因为它让 Java API 设计师能够创建可用于存储任何类型对象的泛型集合类。有关更多信息，请参见第 IV 卷第 5 章。）

- ArrayList 类还有一个构造函数，可让你指定另一个集合对象（通常是另一个数组列表），其项目会被复制到新的数组列表中。这提供了一种轻松复制数组列表的方法，但你也可以使用它将任何其他类型的集合转换为数组列表。

创建数组列表后，可以使用 add 方法向数组列表中添加对象。以下是向数组列表添加字符串的代码：

```
signs.add("Drink Pepsi!");
signs.add("No minors allowed");
signs.add("Say Pepsi, Please");
signs.add("Up You Like It, It Likes You");
signs.add("Dr Pepper 10, 2, 4");
```

如果在创建数组列表时指定了类型，则通过 add 方法添加的对象必须是正确的类型。

你可以通过在 add 方法中列出位置，在列表的特定位置插入对象。请考虑以下语句：

```
ArrayList<String> nums = new ArrayList<String>();
nums.add("One");
nums.add("Two");
nums.add("Three");
nums.add("Four");
nums.add(2, "Two and a half");
```

这些语句执行后，nums 数组列表包含以下字符串：

- One
- Two
- Two and a half
- Three
- Four

向数组列表添加元素时，请牢记以下几点：

- 如果在添加元素时数组列表已达到其容量，数组列表会自动扩展其容量。虽然此容量很灵活，但也效率低下。只要有可能，你都应预计要向数组列表添加多少个元素，并相应地设置列表的初始容量。（你也可以随时通过调用 `ensureCapacity` 方法来更改容量。）
- 与数组一样，数组列表的索引从零开始。使用接受索引号的 `add` 方法版本时，请牢记这一点。
- 在特定索引位置插入元素的 `add` 方法，如果你指定的索引位置没有对象，则会抛出未检查异常 `IndexOutOfBoundsException`。

## 访问元素

要访问数组列表中的特定元素，可以使用 `get` 方法，该方法指定要检索的元素的索引值。以下是一个打印数组列表中所有字符串的 `for` 循环：

```
for (int i = 0; i < nums.size(); i++)
    System.out.println(nums.get(i));
```

这里使用 `size` 方法来设置 `for` 循环索引变量的限制。

访问数组列表中所有元素的最简单方法是使用增强的 `for` 语句，它让你无需处理索引或 `get` 方法即可检索元素。例如：

```
for (String s : nums)
    System.out.println(s);
```

这里，`nums` 数组列表中的每个 `String` 元素都会打印到控制台。

如果你需要知道数组列表中特定对象的索引号，并且有对该对象的引用，可以使用 `indexOf` 方法。以下是一个增强的 `for` 循环，它会打印每个字符串的索引号及其字符串：

```
for (String s : nums)
{
    int i = nums.indexOf(s);
    System.out.println("Item " + i + ": " + s);
}
```

根据数组列表的内容，此循环的输出可能如下所示：

```
Item 0: One
Item 1: Two
Item 2: Three
Item 3: Four
```

## 打印 ArrayList

ArrayList 类（以及其他集合类）的 toString 方法旨在方便你快速打印列表的内容。它返回用一组括号括起来的数组列表内容，每个元素值之间用逗号分隔。会调用每个元素的 toString 方法来获取元素值。

请考虑以下语句：

```
ArrayList<String> nums = new ArrayList<String>() ;
nums.add("One") ;
nums.add("Two") ;
nums.add("Three") ;
nums.add("Four") ;
System.out.println(nums) ;
```

运行这些语句后，控制台上会显示以下内容：

```
[One, Two, Three, Four]
```

虽然此输出对实际应用不是很有用，但对于测试目的或调试使用数组列表的程序中的问题很方便。

## 使用迭代器

访问数组列表（或任何其他集合类型）中所有元素的另一种方法是使用迭代器。迭代器是一种特殊类型的对象，其唯一目的是让你遍历集合的元素。

![](img/a7a3ea72276c112c1453bb006c12f3e8_425_0.png)

Java 1.5 引入的增强 for 语句旨在简化使用迭代器的程序。因此，如果你使用的是 Java 1.5 或更高版本，可以使用增强 for 语句代替迭代器。不过，你可能仍会遇到使用迭代器的现有程序，因此你需要知道它们的工作原理。

迭代器对象实现 `Iterator` 接口，该接口作为 `java.util` 包的一部分定义。因此，要使用迭代器，必须导入 `java.util.Iterator` 或 `java.util.*`。`Iterator` 接口仅定义三个方法，如表 3-2 所示。这些方法足以访问集合的每个元素。（实际上，你只需要 `hasNext` 和 `next` 方法。`remove` 方法比较贪婪。）

| 方法 | 说明 |
|---|---|
| `hasNext()` | 如果集合中至少有一个尚未检索的元素，则返回 true |
| `next()` | 返回集合中的下一个元素 |
| `remove()` | 删除最近检索的元素 |

## 迭代器模式

Java 的迭代器遵循一种称为迭代器模式的常见设计模式，当你需要为对象集合提供顺序访问时，此模式非常有用。迭代器模式依赖于接口，因此使用迭代器的代码不需要知道正在迭代的实际类是什么。只要类实现了迭代器接口，就可以对其进行迭代。

`Iterator` 接口本身定义了用于顺序访问的方法。常见的模式是该接口至少提供两个方法：

- **hasNext**：返回一个布尔值，指示是否有另一个项目可用。
- **next**：返回下一个项目。

Java 还为其 `Iterator` 接口定义了第三个方法：`remove`，它删除最近检索的对象。

除了 `Iterator` 接口之外，集合类本身还需要一种获取迭代器对象的方法。它通过 `iterator` 方法实现，该方法仅返回集合的一个 `Iterator` 对象。`iterator` 方法由 `Iterable` 接口定义。因此，任何实现 `Iterable` 接口的对象都有一个提供迭代器的 iterator 方法。

要使用迭代器，首先调用数组列表的 iterator 方法来获取迭代器。然后使用迭代器的 hasNext 和 next 方法来检索集合中的每个项目。通常的做法是使用 while 循环。以下是一个示例：

```
ArrayList<String> nums = new ArrayList<String>();
nums.add("One");
nums.add("Two");
nums.add("Three");
nums.add("Four");

String s;
Iterator e = nums.iterator();
while (e.hasNext())
{
    s = (String)e.next();
    System.out.println(s);
}
```

前五条语句创建一个数组列表并向其中添加四个字符串。接下来，调用 iterator 方法来获取 nums 数组列表的迭代器。hasNext 方法在 while 语句中被调用，next 方法被调用以获取要打印的元素。

![](img/a7a3ea72276c112c1453bb006c12f3e8_427_0.png)

请注意，next 方法返回的对象必须强制转换为 String。这是因为 Iterator 接口不知道集合中存储的对象类型。因此，它只是返回一个 Object。在使用此对象之前，必须将其强制转换为正确的类型。

## 更新元素

可以使用 set 方法将现有对象替换为另一个对象。请考虑以下示例：

```
ArrayList<String> nums = new ArrayList<String>();
nums.clear();
nums.add("One");
nums.add("Two");
nums.add("Three");
System.out.println(nums);
nums.set(0, "Uno");
nums.set(1, "Dos");
nums.set(2, "Tres");
System.out.println(nums);
```

