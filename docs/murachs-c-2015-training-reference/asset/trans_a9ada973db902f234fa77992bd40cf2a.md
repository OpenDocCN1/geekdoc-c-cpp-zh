

## 数组 Length 属性的语法

```
arrayName.Length
```

## 计算总计数组平均值的代码

```
decimal[] totals = {14.95m, 12.95m, 11.95m, 9.95m};
decimal sum = totals[0] + totals[1] + totals[2] + totals[3];
decimal average = sum/4;
```

## 将 0 到 9 的数字放入数组的代码

```
int[] numbers = new int[10];
for (int i = 0; i < numbers.Length; i++)
    numbers[i] = i;
```

## 在消息框中显示 numbers 数组的代码

```
string numbersString = "";
for (int i = 0; i < numbers.Length; i++)
    numbersString += numbers[i] + " ";
MessageBox.Show(numbersString, "Numbers Test");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_246_0.png)

## 使用 for 循环计算 totals 数组平均值的代码

```
decimal sum = 0.0m;
for (int i = 0; i < totals.Length; i++)
    sum += totals[i];
decimal average = sum/totals.Length;
```

## 在消息框中显示 totals 数组的代码

```
string totalsString = "";
for (int i = 0; i < totals.Length; i++)
    totalsString += totals[i] + "\n";
MessageBox.Show("The totals are:\n" +
    totalsString + "\n" +
    "Sum: " + sum + "\n" +
    "Average: " + average, "Totals Test");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_246_1.png)

## 如何使用 foreach 循环处理数组

虽然可以使用 for 循环处理数组的元素，但使用 foreach 语句编写 foreach 循环通常更简单。图 8-4 演示了如何操作。

编写 foreach 循环时，先输入 foreach 关键字，后跟一组圆括号。在圆括号内，输入数组元素的数据类型、要用于访问元素的名称、in 关键字以及数组名称。也可以使用 var 关键字代替数据类型，在这种情况下，类型将从数组的类型推断出来。

接下来，可以编写一个或多个使用元素名称来处理元素的语句。如果 foreach 循环包含两个或更多语句，则必须在其周围加上花括号。否则，可以省略花括号。

执行 foreach 循环时，其语句会针对数组中的每个元素执行一次。例如，本图中的第一个示例展示了如何使用 foreach 循环显示前一个图中 numbers 数组的元素。同样，第二个示例计算 totals 数组的平均值，第三个示例显示 totals 数组中的元素。

将这些示例与前一个图中的 for 循环示例进行比较，你会发现 foreach 循环不那么复杂。特别是，使用 foreach 循环时，不需要使用计数器变量，也不需要使用索引从数组中获取元素。因此，使用 foreach 循环通常比使用 for 循环更简单。

但是，你应该意识到，仍然有时需要使用 for 循环来处理数组。例如，如果只想访问数组中的某些元素，则需要使用 for 循环。如果想使用计数器变量为数组元素赋值（如图 8-3 中的第二个示例所示），也需要使用 for 循环。

## foreach 循环的语法

```
foreach (type elementName in arrayName)
{
    statements
}
```

## 在消息框中显示 numbers 数组的代码

```
string numbersString = "";
foreach (int number in numbers)
{
    numbersString += number + " ";
}
MessageBox.Show(numbersString, "Numbers Test");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_248_0.png)

## 计算 totals 数组平均值的代码

```
decimal sum = 0.0m;
foreach (decimal total in totals)
    sum += total;
decimal average = sum/totals.Length;
```

## 在消息框中显示 totals 数组的代码

```
string totalsString = "";
foreach (decimal total in totals)
    totalsString += total + "\n";
MessageBox.Show("The totals are:\n" +
    totalsString + "\n" +
    "Sum: " + sum + "\n" +
    "Average: " + average,
    "Totals Test");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_248_1.png)

## 说明

- 可以使用 foreach 循环访问数组的每个元素。也可以使用 foreach 循环处理集合（如本章后面将学习的集合）。

## 如何处理矩形数组

本章迄今已展示如何使用一个索引来存储一维数组元素。现在，你将学习如何处理使用两个索引的矩形数组。可以将矩形数组视为具有行和列的表。由于矩形数组以二维存储数据，因此也称为二维数组。

虽然可以创建包含两个以上维度的数组，但这种情况很少需要。但是，如果确实需要使用具有三个或更多维度的数组，可以扩展接下来将学习的二维技术。

### 如何创建矩形数组

图 8-5 展示了如何创建矩形数组。为此，在数据类型声明后的方括号内输入一个逗号。这表示数组将具有两个维度。然后，使用 new 关键字创建数组时，指定数组的行数，后跟一个逗号，再后跟数组的列数。

本图中的第一个语句创建一个整数矩形数组。在此例中，该数组有三行两列。该语句执行后，数组中的每个元素都将被赋予默认值 0（如图 8-1 所述）。

### 如何为矩形数组赋值

创建数组后，可以为其赋值。为此，使用行索引和列索引引用数组的每个元素。图 8-5 中的索引值表对此进行了说明。由于此数组由四行四列组成，索引值范围从 0,0 到 3,3。

要为矩形数组的元素赋值，可以如第一个示例所示，为每个元素编写一条语句。这些语句为本图中第一个语句创建的 numbers 数组的元素赋值。

也可以在声明矩形数组时为其赋值，如第二、第三和第四个示例所示。在此处，第二个示例创建 numbers 数组，并在外层花括号内编写三组花括号来为其赋值。三组内层花括号表示数组中的三行，这些花括号中的值被赋给每行中的两列。第三个示例的工作方式相同，只是使用字符串对象而不是 int 值。第四个示例也创建一个字符串数组，但它从指定的值推断数据类型。因此，它使用 new 关键字。

## 如何创建矩形数组

创建矩形数组的语法

```
type[,] arrayName = new type[rowCount,columnCount];
```

创建 3x2 数组的语句

```
int[,] numbers = new int[3,2];
```

## 如何为矩形数组赋值

引用矩形数组元素的语法

```
arrayName[rowIndex, columnIndex]
```

4x4 矩形数组元素的索引值

| 0,0 | 0,1 | 0,2 | 0,3 |
|---|---|---|---|
| 1,0 | 1,1 | 1,2 | 1,3 |
| 2,0 | 2,1 | 2,2 | 2,3 |
| 3,0 | 3,1 | 3,2 | 3,3 |

## 为 numbers 数组赋值的代码

```
numbers[0,0] = 1;
numbers[0,1] = 2;
numbers[1,0] = 3;
numbers[1,1] = 4;
numbers[2,0] = 5;
numbers[2,1] = 6;
```

## 使用一条语句创建 3x2 数组并赋值的代码

```
int[,] numbers = { {1,2}, {3,4}, {5,6} };
```

## 创建并为 3x2 字符串数组赋值的代码

```
string[,] products =
{{"CS2015", "Murach's C# 2015"},
{"JAVAPRG", "Murach's Java Programming"},
{"ASP46CS", "Murach's ASP.NET 4.6 with C# 2015"}};
```

## 创建字符串数组的另一种方法

```
var products = new[,]
{{"CS2015", "Murach's C# 2015"},
{"JAVAPRG", "Murach's Java Programming"},
{"ASP46CS", "Murach's ASP.NET 4.6 with C# 2015"}};
```

## 说明

- 矩形数组使用两个索引来存储数据。可以将这种类型的数组视为具有行和列的表。矩形数组有时也称为二维数组。

- 虽然很少需要，但可以扩展这种二维语法来处理具有两个以上维度的数组。

