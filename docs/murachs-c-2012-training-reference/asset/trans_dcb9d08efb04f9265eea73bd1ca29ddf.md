

## 检查字符串是否包含小数值的方法

```
public bool IsDecimal(TextBox textBox, string name)
{
    string s = textBox.Text;
    int decimalCount = 0;
    bool validDecimal = true;
    foreach (char c in s)
    {
        if ((c == '0' || c == '1' || c == '2' || // numeric chars
             c == '3' || c == '4' || c == '5' ||
             c == '6' || c == '7' || c == '8' ||
             c == '9' || c == '.' ||
             c == '$' || c == '%' || c == ',' || // formatting chars
             c == '-'))
        {
            validDecimal = false;
            break;
        }
        if (c == '.')
        {
            decimalCount++;
        }
    }
    if (validDecimal && decimalCount <= 1)
    {
        return true;
    }
    else
    {
        MessageBox.Show(name + " must be a decimal value.",
                        "Entry Error");
        textBox.Focus();
        return false;
    }
}
```

## 从数字字符串中去除格式字符的方法

```
public string Strip(string s)
{
    foreach (char c in s)
    {
        if (c == '$' || c == '%' || c == ',' || c == '.')
        {
            int i = s.IndexOf(c);
            s = s.Remove(i, 1);
        }
    }
    return s;
}
```

## 调用上述两个方法的代码

```
decimal monthlyInvestment = 0;
if (IsDecimal(txtMonthlyInvestment, "Monthly Investment"))
    monthlyInvestment = Convert.ToDecimal(
        Strip(txtMonthlyInvestment.Text));
```

## 如何使用 StringBuilder 类

当你使用 String 类创建字符串时，该字符串具有固定长度和值。换句话说，String 类创建的字符串是不可变的。然后，当你为字符串变量赋予新值时，原始 String 对象会被删除，并替换为包含新值的新 String 对象。

不过，处理字符串的另一种方法是使用 StringBuilder 类。这样，你可以创建可变的 StringBuilder 对象，从而在对象中添加、删除或替换字符。这使得编写某些类型的字符串处理例程更加容易，并且这些例程运行效率更高。因此，你应该对那些在字符串中追加、插入、删除或替换字符的字符串处理例程使用 StringBuilder 类，尤其是在处理占用大量系统资源的长字符串时。

在图 9-9 中，你可以看到用于处理从 StringBuilder 类创建的字符串的一些最有用的属性和方法。如你所见，你可以使用索引来引用 StringBuilder 对象中的字符，并且可以使用 Length 属性来获取字符串中的字符数，这与使用 String 对象一样。你也可以在 StringBuilder 对象上使用 Insert、Remove 和 Replace 方法。但是，这些方法不返回新字符串，而是更改现有字符串。

创建 StringBuilder 对象时，可以编写一个或两个参数来分配初始值、初始容量或两者兼具。第一个示例中的语句说明了此工作原理。在此，第一条语句不包含任何参数，因此 StringBuilder 对象的默认容量为 16 个字符，初始值为空字符串。第二条语句创建一个初始容量为 10 的 StringBuilder 对象。第三条和第四条语句类似，但它们为对象指定了初始值。

此图中的第二个示例展示了如何使用 StringBuilder 类的五个方法。在此，第一条语句创建一个初始容量为 10 的 StringBuilder 对象，第二条语句向对象追加一个 10 个字符的电话号码。第三条和第四条语句向字符串插入句点以格式化该号码。第五条语句删除区号及其后的句点。第六条语句将剩余的句点替换为连字符。最后一条语句将 StringBuilder 对象中存储的字符转换为字符串。

此示例还展示了 StringBuilder 对象在必要时如何自动增加其容量。在此，StringBuilder 对象在创建时的容量为 10，并且该容量保持为 10，直到插入第一个句点。然后，为了能够存储 11 个字符，StringBuilder 对象会自动将其容量加倍至 20。

## 创建 StringBuilder 对象的语法

```
StringBuilder variableName = new StringBuilder([value][, [capacity]]);
```

## StringBuilder 类的常用属性和方法

| 索引器 | 描述 |
|---|---|
| [index] | 获取指定位置的字符。 |
| 属性 | 描述 |
| Length | 获取字符串中的字符数。 |
| Capacity | 获取或设置字符串可容纳的字符数。 |
| 方法 | 描述 |
| Append(string) | 将指定字符串添加到字符串末尾。 |
| Insert(index, string) | 将指定字符串插入字符串的指定索引处。 |
| Remove(startIndex, count) | 从指定索引处开始，从字符串中删除指定数量的字符。 |
| Replace(oldString, newString) | 将旧字符串的所有出现替换为新字符串。 |
| ToString() | 将 StringBuilder 对象转换为字符串。 |

## 创建并初始化 StringBuilder 对象的语句

```
StringBuilder address1 = new StringBuilder(); // Capacity is 16
StringBuilder address2 = new StringBuilder(10); // Capacity is 10
StringBuilder phoneNumber1 =
    new StringBuilder("9775551212"); // Capacity is 16
StringBuilder phoneNumber2 =
    new StringBuilder("9775551212", 10); // Capacity is 10
```

## 创建电话号码并插入连字符的代码

```
StringBuilder phoneNumber = new StringBuilder(10); // Capacity is 10
phoneNumber.Append("9775551212"); // Capacity is 10
phoneNumber.Insert(3, "-"); // Capacity is 20
phoneNumber.Insert(7, "-"); // 977-555-1212
phoneNumber.Remove(0, 4); // 555-1212
phoneNumber.Replace(".", "-"); // 555-1212
lblPhoneNumber.Text = phoneNumber.ToString(); // 555-1212
```

## 描述

- 与 string 对象不同，StringBuilder 对象是可变的，这意味着它们可以被更改。
- StringBuilder 对象的容量是分配给它的内存量。在必要时，该容量会自动增加。如果在创建 StringBuilder 对象时未设置初始容量，则默认值为 16 个字符。
- StringBuilder 类是 System.Text 命名空间的成员。

## 如何格式化数字、日期和时间

在第 4 章中，你学习了如何将标准数字格式应用于数字。然后，在本章前面，你学习了如何将标准格式应用于日期和时间。但是，你也可以对数字、日期和时间应用自定义格式。

## 如何格式化数字

图 9-10 展示了如何使用 String 类的 Format 方法来格式化数字。由于这是一个静态方法，你直接从 String 类而不是从该类的实例访问它。此方法的结果是一个包含格式化数字的字符串。

如你在此方法的语法中所见，第一个参数是一个字符串。该字符串包含要格式化的值或值的格式规范。在此字符串之后，你指定要格式化的一个或多个值。在大多数情况下，你将使用此方法来格式化单个值。

对于要格式化的每个值，你在字符串参数中编写一个格式规范。该规范分为三部分。第一部分指示要格式化的值。由于值从零开始编号，你通常会编写零来指示要格式化第一个值。下一部分指示格式化值的宽度及其对齐方式。在大多数情况下，你将省略规范的这一部分。

格式规范的第三部分包含实际的格式字符串。该字符串可以包含多个格式。如果只指定一个格式，则它用于所有格式。如果指定两个格式，则第一个用于正数和零值，第二个用于负数。如果指定了所有三个格式，则第一个用于正数，第二个用于负数，第三个用于零值。

每个格式可以由此图中列出的标准数字格式代码之一组成。例如，如果你想将数字格式化为货币，可以编写类似于此图中第一条语句的语句。在此，用大括号括起来的格式规范指示第一个值 (0) 应使用货币格式 (c) 进行格式化。然后，将此规范用引号括起来以指示它是字符串文本。这样，它就可以作为参数传递给 String 类的 Format 方法。

如果标准数字格式代码未提供你想要的格式，你可以使用此图中呈现的自定义代码创建自己的格式。例如，第二条语句使用这些代码来创建自定义货币格式。在此，第一个格式字符串指示正数和值 0 应使用小数点和千位分隔符（如果适用）进行格式化。此外，小数点左侧的第一个数字和小数点右侧的前两个数字始终包含在内，即使它们是零。其他数字仅在非零时包含在内。

