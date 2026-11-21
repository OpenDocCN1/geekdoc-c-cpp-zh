

## 如何处理数组

既然你已经了解如何声明数组并为其元素赋值，现在就可以学习如何处理数组中的值了。图 8-3 介绍了执行此操作的一些基本技术。

该图首先介绍了数组的 Length 属性，该属性用于获取数组中的元素数量。在处理数组时，你将频繁使用此属性。

该图中的第一个示例展示了如何从数组中获取值并计算元素的平均值。在此处，第一条语句声明了一个包含四个 double 值的 totals 数组。然后，第二条语句将 sum 变量设置为数组中四个元素的总和。最后，第三条语句通过将总和除以四来计算这些元素的平均值。

第二个示例使用 for 循环将 0 到 9 的数字放入数组中。在此处，第一条语句声明了一个名为 numbers 且包含 10 个 int 值的数组。然后，for 循环将循环计数器的值赋给数组中的每个元素。

第三个示例使用 for 循环在消息框中显示 numbers 数组的元素。在此处，第一条语句声明了一个字符串变量。然后，for 循环访问 numbers 数组的每个元素，并将字符串和一个空格追加到字符串变量中。当 for 循环结束后，下一条语句在消息框中显示包含这些数字的字符串。

第四个示例展示了如何使用循环计算 totals 数组中元素的平均值。在此处，第一条语句声明了 sum 变量。然后，for 循环获取数组中每个元素的值，并将该值添加到 sum 变量的当前值中。循环结束后，下一条语句使用 sum 变量和数组的 Length 属性来计算平均值。如果将此代码与第一个示例中的代码进行比较，你会发现它们都完成了相同的任务。但是，无论 totals 数组包含 4 个还是 400 个值，此示例中的代码都能同样好地工作。因此，在处理数组时，使用循环通常是有意义的。

最后一个示例展示了如何在消息框中显示 totals 数组的元素，以及数组的总和和平均值。与第三个示例类似，此示例使用 for 循环将数组中的值格式化为字符串。然后，它在消息框中显示该字符串以及总和和平均值。

### 使用数组 Length 属性的语法

```
arrayName->Length
```

### 计算 totals 数组平均值的代码

```
array<double>^ totals = {14.95, 12.95, 11.95, 9.95};
double sum = totals[0] + totals[1] + totals[2] + totals[3];
double average = sum/4;
```

### 将 0 到 9 的数字放入数组的代码

```
array<int>^ numbers = gcnew array<int>(10);
for (int i = 0; i < numbers->Length; i++)
    numbers[i] = i;
```

### 在消息框中显示 numbers 数组的代码

```
String^ numbersString = "";
for (int i = 0; i < numbers->Length; i++)
    numbersString += numbers[i] + " ";
MessageBox::Show(numbersString, "Numbers Test");
```

![](img/d01353d46586237b3644ce924377c2d1_222_0.png)

### 使用 for 循环计算 totals 数组平均值的代码

```
double sum = 0.0;
for (int i = 0; i < totals->Length; i++)
    sum += totals[i];
double average = sum/totals->Length;
```

### 在消息框中显示 totals 数组的代码

```
String^ totalsString = "";
for (int i = 0; i < totals->Length; i++)
    totalsString += totals[i] + "\n";
MessageBox::Show("The totals are: \n" + totalsString + "\n" +
    "Sum: " + sum + "\n" + "Average: " + average,
    "Totals Test");
```

![](img/d01353d46586237b3644ce924377c2d1_222_1.png)

## 如何使用 for each 循环处理数组

虽然你可以使用 for 循环处理数组的元素，但使用 for each 语句来编写 for each 循环通常更容易。图 8-4 展示了如何执行此操作。

要编写 for each 循环，首先编写 for each 关键字，后跟一组括号。在括号内，你需要编写数组中元素的数据类型、要用于访问元素的名称、in 关键字以及数组的名称。

接下来，你可以编写一条或多条使用元素名称来处理元素的语句。如果 for each 循环包含两条或更多语句，则必须在它们周围编写花括号。否则，可以省略花括号。

执行 for each 循环时，其语句会针对数组中的每个元素执行一次。例如，该图中的第一个示例展示了如何使用 for each 循环显示前一图中 numbers 数组的元素。同样，第二个示例计算 totals 数组的平均值，第三个示例显示 totals 数组中的元素。

如果将这些示例与前一图中的 for 循环示例进行比较，你会发现 for each 循环不那么复杂。特别是，当你使用 for each 循环时，不需要使用计数器变量，也不需要使用索引来获取数组中的元素。因此，使用 for each 循环通常比使用 for 循环更容易。

但是，你应该意识到，仍然有时需要使用 for 循环来处理数组。例如，如果你只想访问数组中的某些元素，则需要使用 for 循环。如果你想使用计数器变量为数组元素赋值（如图 8-3 中的第二个示例所示），也需要使用 for 循环。

### for each 循环的语法

```
for each (type elementName in arrayName)
{
    statements
}
```

### 在消息框中显示 numbers 数组的代码

```
String^ numbersString = "";
for each (int number in numbers)
{
    numbersString += number + " ";
}
MessageBox::Show(numbersString, "Numbers Test");
```

![](img/d01353d46586237b3644ce924377c2d1_224_0.png)

### 计算 totals 数组平均值的代码

```
double sum = 0.0;
for each (double total in totals)
    sum += total;
double average = sum/totals->Length;
```

### 在消息框中显示 totals 数组的代码

```
String^ totalsString = "";
for each (double total in totals)
    totalsString += total + "\n";
MessageBox::Show("The totals are: \n" + totalsString + "\n" +
    "Sum: " + sum + "\n" + "Average: " + average,
    "Totals Test");
```

![](img/d01353d46586237b3644ce924377c2d1_224_1.png)

### 说明

- 你可以使用 for each 循环访问数组的每个元素。你也可以使用 for each 循环处理集合，例如你将在本章后面学习到的集合。

## 如何处理矩形数组

迄今为止，本章已展示了如何使用带有一个索引的一维数组来存储元素。现在，你将学习如何处理使用两个索引的矩形数组。你可以将矩形数组视为具有行和列的表格。由于矩形数组以两个维度存储数据，因此它们也被称为二维数组。

虽然可以创建包含两个以上维度的数组，但这很少需要。但是，如果你确实需要使用具有三个或更多维度的数组，可以扩展你接下来将学习的二维技术。

### 如何创建矩形数组

图 8-5 展示了如何创建矩形数组。为此，你需要在数据类型后的尖括号内编写维度的数量。例如，对于矩形数组，你需要编写数字 2。然后，在使用 gcnew 关键字创建数组时，你需要在括号内指定数组的行数，后跟列数。

该图中的第一条语句创建了一个整数矩形数组。在此例中，该数组有三行两列。此语句执行后，数组中的每个元素都将被赋予默认值 0，如图 8-1 所述。

### 如何为矩形数组赋值

创建数组后，可以为其赋值。为此，你需要使用行索引和列索引来引用数组的每个元素。图 8-5 中显示的索引值表对此进行了说明。由于此数组包含四行四列，因此索引值范围从 0,0 到 3,3。

要为矩形数组的元素赋值，可以像第一个示例所示，为每个元素编写一条语句。这些语句为本图中第一条语句创建的 numbers 数组的元素赋值。

你也可以在声明矩形数组时为其赋值，如第二个和第三个示例所示。在此处，第二个示例创建 numbers 数组，并在外层一组花括号内编写三组花括号来为其赋值。三组内层花括号代表数组中的三行，这些花括号中的值被分配给每行中的两列。第三个示例的工作方式相同，只是它使用字符串对象而不是 int 值。

