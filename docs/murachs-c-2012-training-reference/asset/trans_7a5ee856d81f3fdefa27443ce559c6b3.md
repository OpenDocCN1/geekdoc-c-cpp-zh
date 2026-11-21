

## 创建字符串元素列表的语句

```
List<string> titles = new List<string>();
```

## 创建小数元素列表的语句

```
List<decimal> prices = new List<decimal>();
```

## 创建容量为 3 的字符串列表的语句

```
List<string> lastNames = new List<string>(3);
```

## List<> 类的常用属性和方法

| 索引器 | 说明 |
| --- | --- |
| [index] | 获取或设置指定索引处的元素。列表中第一个项目的索引为 0。 |
| 属性 | 说明 |
| Capacity | 获取或设置列表可容纳的元素数量。 |
| Count | 获取列表中的元素数量。 |
| 方法 | 说明 |
| Add(object) | 将元素添加到列表末尾并返回该元素的索引。 |
| Clear() | 从列表中删除所有元素并将其 Count 属性设置为零。 |
| Contains(object) | 返回一个布尔值，指示列表是否包含指定对象。 |
| Insert(index, object) | 在列表的指定索引处插入元素。 |
| Remove(object) | 从列表中删除指定对象的第一个出现项。 |
| RemoveAt(index) | 删除列表中指定索引处的元素。 |
| BinarySearch(object) | 在列表中搜索指定对象并返回该对象的索引。 |
| Sort() | 将列表中的元素按升序排列。 |

## 导致名称列表大小增加的代码

```
List<string> lastNames = new List<string>(3);
lastNames.Add("Boehm");
lastNames.Add("Vasquez");
lastNames.Add("Murach");
lastNames.Add("Taylor");    //Capacity is doubled to 6 elements
lastNames.Add("Holland");
lastNames.Add("Steelman");
lastNames.Add("Slikoff");   //Capacity is doubled to 12 elements
```

## 描述

- 列表是一个集合，会自动调整其容量以容纳新元素。
- 列表的默认容量为 0 个元素，但创建列表时可以指定不同的容量。当列表中的元素数量超过其容量时，容量会自动翻倍。
- List<> 类位于 System.Collections.Generic 命名空间中。

图 8-14 的第 2 部分展示了如何使用 List<> 类的一些方法来处理列表中的元素。这里，第一个示例创建一个小数值列表。与您在本图第 1 部分中看到的语句不同，此示例使用集合初始化器为列表赋值。使用集合初始化器时，您不必使用 Add 方法将元素添加到列表。相反，您可以像这里所示一样在花括号内编码元素。

第二个示例展示了如何使用索引来引用列表中的元素。这样做的语法与引用数组中元素的语法相同。您只需在列表名称后的方括号中指定索引，即可返回该元素。

第三个示例展示了如何从列表中插入和删除元素。这里，一个值为 2745.73 的新元素被插入到名为 salesTotals 的列表开头。结果，列表中的其他四个值下移一个索引。然后，删除列表的第二个元素，其他三个值上移一个索引。最终结果是第一个元素被一个新元素替换。

第四个示例使用 foreach 循环在消息框中显示 salesTotals 列表中的元素。如您所见，这与数组的工作方式相同。

第五个示例展示了如何使用 Contains 方法检查 salesTotals 列表是否包含某个对象。如果包含，则使用 Remove 方法从列表中删除该对象。在此示例中，该对象包含小数值 2745.73。但是，无论对象包含何种数据类型，此操作都适用。

第六个示例展示了如何对列表中的元素进行排序和搜索。这里，第一条语句使用 Sort 方法对 salesTotals 列表中的元素进行排序。然后，第二条语句使用 BinarySearch 方法搜索包含小数值 4398.55 的元素。

在此示例中，您应该注意，与 Array 类的 Sort 方法不同，List<> 类的 Sort 方法是一个实例方法。因此，您从列表对象调用它。BinarySearch 方法也是如此。否则，这些方法的工作方式相似。

## 从列表中检索值的语法

```
listName[index]
```

## 创建保存小数值列表的代码

```
List<decimal> salesTotals = new List<decimal>()
{ 3275.68m, 4398.55m, 5289.75m, 1933.98m };
```

## 从列表中检索第一个值的代码

```
decimal sales1 = salesTotals[0]; // sales1 = 3275.68
```

## 从列表中插入和删除元素的代码

```
salesTotals.Insert(0, 2745.73m); // insert a new first element
sales1 = salesTotals[0]; // sales1 = 2745.73
decimal sales2 = salesTotals[1]; // sales2 = 3275.68
salesTotals.RemoveAt(1); // remove the second element
sales2 = salesTotals[1]; // sales2 = 4398.55
```

## 在消息框中显示列表的代码

```
string salesTotalsString = "";
foreach (decimal d in salesTotals)
    salesTotalsString += d.ToString() + "\n";
MessageBox.Show(salesTotalsString, "Sales Totals");
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_262_0.png)

## 检查列表中是否存在元素并将其删除（如果存在）的代码

```
decimal x = 2745.73m;
if (salesTotals.Contains(x))
    salesTotals.Remove(x);
```

## 对列表进行排序和搜索的代码

```
salesTotals.Sort();
int sales2Index = salesTotals.BinarySearch(sales2);
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_262_1.png)

## 如何使用排序列表

您还可以使用图 8-15 中描述的 SortedList<> 类来实现集合。由于 SortedList 类同时存在于 System.Collections 和 System.Collections.Generic 命名空间中，使用 SortedList<> 类时需要确保编写正确的 using 语句。本图中的示例使用的是 System.Collections.Generic 命名空间中的 SortedList<> 类。

当您需要根据键值查找列表中的值时，排序列表非常有用。例如，如果排序列表由项目编号和单价组成，则键为项目编号。然后，列表可用于查找任何项目编号的单价。排序列表中的每个项实际上是一个包含两个属性（Key 和 Value）的 KeyValuePair<> 结构。这里，Value 属性可以存储值类型或引用类型。

与列表一样，您可以通过在创建列表时在括号中指定元素数量来设置排序列表的初始容量。然后，如果程序执行过程中列表中的元素数量超过容量，容量会自动翻倍。

本图中的第一个示例展示了一种创建和加载排序列表的方法。向排序列表添加元素时，您需要指定键及其关联的值。在此示例中，键是员工姓名，值是这些员工的销售总额。请注意，尽管此列表中的键是按字母顺序添加的，但排序列表会自动按键值对自身进行排序，与元素添加的顺序无关。

第二个示例展示了创建和加载相同排序列表的另一种方法。这里，不使用 Add 方法向列表添加元素，而是使用集合初始化器。请注意，由于排序列表的每个元素包含两个值，因此每个元素都包含在外部花括号内的花括号中。

第三个示例展示了如何根据键在排序列表中查找值。这里，将“Lewis”指定为元素的键。结果，该键返回小数值 5289.75。

第四个示例创建一个包含排序列表中键和值的字符串。首先，它声明并初始化字符串。然后，它使用 foreach 循环检索排序列表中的每个 KeyValuePair。在 foreach 循环中，它使用 KeyValuePair 结构的 Key 和 Value 属性来访问每个元素的键和值。在此示例中，键和值之间放置一个制表符字符，键/值对之后放置一个换行符字符。

由于排序列表使查找键并返回其对应值变得容易，因此当您需要执行此类查找时，它是理想的集合。使用常规列表执行相同任务会困难得多。但是，当您需要按索引查找元素时，常规列表工作正常。

