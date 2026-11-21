

## 如何使用交错数组

图 8-8 展示了如何使用交错数组。由于本图中的示例与图 8-6 中所示的用于使用矩形数组的示例类似，你不应该在理解其工作原理上遇到太大困难。但是，你应该注意这些示例中的两点不同。

首先，在内层 for 循环中使用两组方括号来引用数组中的每个元素。其次，内层循环使用 Length 属性来获取每行中的列数。如果你记住交错数组中的每一行都是一个数组，这很合理。你必须使用 Length 属性，因为每行的长度可能不同。因此，你不能像使用矩形数组那样使用 GetLength 方法来返回行中的列数。

## 在消息框中显示 numbers 数组的代码

```
string numbersString = "";
for (int i = 0; i < numbers.GetLength(0); i++)
{
    for (int j = 0; j < numbers[i].Length; j++)
        numbersString += numbers[i][j] + " ";
    numbersString += "\n";
}
MessageBox.Show(numbersString, "Jagged Numbers Test");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_256_0.png)

## 在消息框中显示 titles 数组的代码

```
string titlesString = "";
for (int i = 0; i < titles.GetLength(0); i++)
{
    for (int j = 0; j < titles[i].Length; j++)
        titlesString += titles[i][j] + "|";
    titlesString += "\n";
}
MessageBox.Show(titlesString, "Jagged Titles Test");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_256_1.png)

## 描述

- 由于交错数组中每行的列数各不相同，你不能使用 GetLength 方法来获取行的长度。相反，你必须使用该行数组的 Length 属性。

## 使用数组的更多技能

既然你已经了解如何使用一维数组、矩形数组和交错数组，现在可以学习一些使用数组的额外技能了。

## 如何使用 Array 类

由于数组实际上是 Array 类的一个实例，你可以使用此类的属性和方法来处理你的数组。图 8-9 介绍了你最可能使用的属性和方法。

你已经了解了如何使用 Length 属性和 GetLength 方法。你可能想使用的另一个属性是 GetUpperBound 方法，它返回数组给定维度中最后一个元素的索引。本图中的第一个示例说明了 GetLength 和 GetUpperBound 方法之间的区别。在这里，你可以看到，对于包含四个元素的一维数组，GetLength 方法返回值为 4。相比之下，GetUpperBound 方法返回值为 3，因为这四个元素使用的索引值为 0 到 3。

虽然本示例中使用的数组的元素已赋值，但你应该意识到，无论是否为数组赋值，GetLength 和 GetUpperBound 方法都返回相同的值。换句话说，这些方法仅取决于为数组声明的元素数量。Length 属性也是如此。

Array 类的 Sort 方法允许你对一维数组中的元素进行排序。本图中的第二个示例对此进行了说明。在这里，第一条语句声明了一个由三个姓氏组成的数组。然后，使用 Sort 方法对该数组中的名称进行排序。请注意，由于此方法是静态方法，它是从 Array 类而不是从数组本身调用的。数组排序后，将创建一个包含元素按升序排列的值的字符串。然后，该字符串在消息框中显示。

第三个示例展示了如何使用 BinarySearch 方法在一维数组中查找值。此代码使用 BinarySearch 方法获取 employees 数组中指定员工的索引。然后，使用此索引从 salesAmounts 数组中获取相应的销售金额。

为了使 BinarySearch 方法正常工作，数组必须按升序排列。如果不是，此方法通常无法找到指定的值，即使该值存在于数组中。当 BinarySearch 方法无法找到指定的值时，它将返回一个负值。然后，如果你尝试使用此值来访问数组中的元素，将抛出 IndexOutOfRangeException。

## Array 类的常用属性和方法

| 属性 | 描述 |
|---|---|
| Length | 获取数组所有维度中的元素数量。 |

| 实例方法 | 描述 |
|---|---|
| GetLength(dimension) | 获取数组指定维度中的元素数量。 |
| GetUpperBound(dimension) | 获取数组指定维度中最后一个元素的索引。 |

| 静态方法 | 描述 |
|---|---|
| Copy(array1, array2, length) | 将一个数组中的一些或所有值复制到另一个数组。有关详细信息，请参见图 8-10。 |
| BinarySearch(array, value) | 在按升序排列的一维数组中搜索具有指定值的元素并返回该元素的索引。 |
| Sort(array) | 将一维数组中的元素排序为升序。 |

## 使用 GetLength 和 GetUpperBound 方法的代码

```
int[] numbers = new int[4] {1, 2, 3, 4};
int length = numbers.GetLength(0); // length = 4
int upperBound = numbers.GetUpperBound(0); // upperBound = 3
```

## 使用 Sort 方法的代码

```
string[] lastNames = {"Boehm", "Taylor", "Murach"};
Array.Sort(lastNames);
string message = "";
foreach (string lastName in lastNames)
    message += lastName + "\n";
MessageBox.Show(message, "Sorted Last Names");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_258_0.png)

## 使用 BinarySearch 方法的代码

```
string[] employees = {"AdamsA", "FinkleP", "LewisJ", "PotterE"};
decimal[] salesAmounts = {3275.68m, 4298.55m, 5289.57m, 1933.98m};
int index = Array.BinarySearch(employees, "FinkleP");
decimal salesAmount = salesAmounts[index]; // salesAmount = 4298.55
```

## 注意

- BinarySearch 方法仅适用于元素按升序排列的数组。如果数组不是按升序排列的，则必须在使用 BinarySearch 方法之前使用 Sort 方法对数组进行排序。

## 如何引用和复制数组

由于数组是从类创建的，它们是引用类型。这意味着数组变量包含对数组对象的引用，而不是数组中的实际值。正因为如此，你可以使用两个或多个变量来引用同一个数组。图 8-10 中的第一个示例对此进行了说明。

本示例中的第一条语句声明了一个名为 inches1 的数组变量，创建了一个包含三个元素的数组，并为这些元素赋值。然后，第二条语句声明了另一个名为 inches2 的数组变量，并将 inches1 变量的值赋给它。由于 inches1 变量包含对数组的引用，这意味着 inches2 变量现在包含对同一数组的引用。因此，如果你使用 inches2 变量更改数组中的任何元素（如第三条语句所示），那么当你使用 inches1 变量引用数组时，这些更改将被反映出来。

一旦声明了数组的长度，它就不能增长或缩小。换句话说，数组是不可变的。但是，你可以使用现有的数组变量来引用另一个包含更多或更少元素的数组。为此，你只需创建新数组并将其赋给现有变量，如本图中的第二个示例所示。在这里，一个包含 20 个元素的数组被赋给 inches1 变量，该变量最初只包含三个元素。请注意，执行此语句时，除非有另一个数组变量引用原始数组，否则原始数组将被丢弃。在此例中，inches2 变量引用原始数组，因此该数组被保留。

如果你想创建数组的副本，可以使用本图所示的 Array 类的 Copy 方法。然后，每个数组变量将指向数组元素的自己的副本，对一个数组所做的任何更改都不会影响另一个数组。

你可以使用两种技术来复制数组的元素。首先，你可以通过指定源数组、目标数组和要复制的元素数量，从第一个元素开始复制数组中的一个或多个元素。本图中的第三个示例对此进行了说明。在这里，名为 inches 的数组的所有元素都被复制到名为 centimeters 的数组中。请注意，使用 inches 数组的 Length 属性来指定要复制的元素数量。

你还可以从第一个元素以外的元素开始复制数组中的一个或多个元素。为此，你指定要复制的第一个元素的索引。此外，你指定目标数组中要存储源数组第一个元素的元素的索引。

本图中的最后一个示例对此进行了说明。在这里，第一条语句创建了一个包含三个字符串值的数组，第二条语句创建了一个可以容纳两个字符串值的数组。然后，第三条语句将第一个数组中的第二个字符串和第三个字符串复制到第二个数组中。为此，前两个参数指定源数组和起始索引 1（第二个元素）。然后，接下来的两个参数指定目标数组和起始索引 0（第一个元素）。最后，最后一个参数指定应复制两个元素。

