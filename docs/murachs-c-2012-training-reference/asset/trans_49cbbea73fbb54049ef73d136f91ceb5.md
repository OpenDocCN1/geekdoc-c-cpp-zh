

## 使用索引访问字符串中字符的代码

```csharp
string chars = "abcdefg";
char a = chars[0]; // 'a'
char b = chars[1]; // 'b'
```

## 使用for循环访问字符串中每个字符的代码

```csharp
string charsAndSpaces = "";
for (int i = 0; i < chars.Length; i++)
{
    charsAndSpaces += chars[i] + " ";
}
MessageBox.Show(charsAndSpaces, "String Test");
```

## 显示的消息框

![](img/02fb839fef7d0d6dbcc9389ed7c298da_284_0.png)

## 使用foreach循环访问字符串中每个字符的代码

```csharp
string charsAndSpaces = "";
foreach (char c in chars)
    charsAndSpaces += c + " ";
MessageBox.Show(charsAndSpaces, "String Test");
```

## 使用StartsWith和EndsWith方法的代码

```csharp
bool startsWithABC = chars.StartsWith("abc"); // true
bool endsWithABC = chars.EndsWith("abc"); // false
```

## 使用IndexOf方法的代码

```csharp
string companyName = "Mike Murach and Associates";
int index1 = companyName.IndexOf(" "); // 4
int index2 = companyName.IndexOf(" ", index1 + 1); // 4
int index3 = companyName.IndexOf("Inc."); // -1
int index4 = companyName.LastIndexOf("."); // 15
```

## 使用Remove、Insert和Replace方法的代码

```csharp
companyName = companyName.Remove(0, index1 + 1);
companyName = companyName.Insert(companyName.Length, ", Inc.");
companyName = companyName.Replace("and", "And"); // Murach And Associates, Inc.
```

## 使用Substring、ToUpper和ToLower方法的代码

```csharp
string firstName = "anne";
string firstLetter = firstName.Substring(0, 1).ToUpper();
string otherLetters = firstName.Substring(1).ToLower();
firstName = firstLetter + otherLetters; // Anne
```

## 将一个字符串复制到另一个字符串的代码

```csharp
string s1 = "abc";
string s2 = s1; // this copies the value stored in s1 to s2
s2 = "def"; // this doesn't change the value stored in s1
```

## 更多处理字符串的代码示例

图9-7展示了一些额外的字符串处理例程。前四个例程解析字符串中的数据。第五个例程向字符串添加字符。第六个例程将字符串中的一些字符替换为其他字符。如果你能理解这些例程中的代码，那么在需要时应该能够编写自己的例程。

第一个例程展示了如何从包含全名的字符串中解析名。在这里，全名被赋值给fullName变量，以便你可视化后续语句如何处理该名称。但在实际中，名称将由用户输入或从文件中读取，因此你不会知道它是什么。

首先，此例程使用Trim方法删除用户可能意外输入的字符串开头和结尾的任何空格。接下来，使用IndexOf方法获取字符串中第一个空格的位置，该位置应位于名和中间名或姓之间。但是，如果该方法在字符串中找不到空格，则返回-1。在这种情况下，后续的if-else语句将整个字符串赋值给名变量。否则，它使用Substring方法将名变量设置为从字符串的第一个字符开始且长度等于第一个空格位置的字符串。

本图中的第二个例程展示了如何将包含地址的字符串解析为地址的各个组成部分。在这种情况下，管道字符(|)分隔地址的每个组成部分。此外，字符串可能以一个或多个空格后跟管道字符开头，并可能以管道字符后跟一个或多个空格结尾。

为了删除字符串开头和结尾的空格，此例程也使用Trim方法。然后，它使用StartsWith和EndsWith方法确定字符串的第一个或最后一个字符是否为管道字符。如果是，Remove方法将该字符从字符串中删除。

接下来的三条语句使用IndexOf方法确定除第一个子字符串外每个子字符串的第一个索引器的索引值。（第一个子字符串将从索引0开始。）为此，它确定下一个管道字符的索引，然后加1。之后，接下来的四条语句将这些索引变量作为Substring方法的参数，以返回街道、城市、州和邮政编码子字符串。要计算每个子字符串的长度，此代码用结束索引减去起始索引，然后从该值中减去1。这得到了不包含管道字符的子字符串的长度。

第三和第四个例程使用Split方法执行与第一和第二个例程相同的操作。如你所见，Split方法可以显著简化你的代码，特别是当你要解析的字符串包含多个元素时。

第五和第六个例程展示了如何向电话号码添加连字符以及将日期中的连字符更改为斜杠。要添加连字符，只需使用Insert方法在适当索引处插入连字符。要将连字符更改为斜杠，请使用Replace方法。

## 从名称字符串解析名的代码

```csharp
string fullName = " Edward C Koop ";    // " Edward C Koop "
fullName = fullName.Trim();            // "Edward C Koop"
int firstSpace = fullName.IndexOf(" "); // 6
string firstName = "";
if (firstSpace == -1)
    firstName = fullName;
else
    firstName = fullName.Substring(0, firstSpace); // Edward
```

## 解析包含地址的字符串的代码

```csharp
string address = " 805 Main Street|Dallas|TX|12345 ";
address = address.Trim();
if (address.StartsWith("|"))
    address = address.Remove(0, 1);
if (address.EndsWith("|"))
    address = address.Remove(address.Length - 1, 1);
int cityIndex = address.IndexOf("|") + 1;
int stateIndex = address.IndexOf("|", cityIndex) + 1;
int zipIndex = address.IndexOf("|", stateIndex) + 1;
string street = address.Substring(0, cityIndex - 1);
string city = address.Substring(cityIndex, stateIndex - cityIndex - 1);
string state = address.Substring(stateIndex, zipIndex - stateIndex - 1);
string zipCode = address.Substring(zipIndex);
```

## 使用Split方法解析名称字符串的代码

```csharp
string fullName = " Edward C Koop ";
fullName = fullName.Trim();
string[] names = fullName.Split(' ');
string firstName = names[0];    // Edward
```

## 使用Split方法解析地址字符串的代码

```csharp
address = address.Trim();
if (address.StartsWith("|"))
    address = address.Remove(0, 1);
string[] columns = address.Split('|');
string street = columns[0];    // 805 Main Street
string city = columns[1];      // Dallas
string state = columns[2];     // TX
string zipCode = columns[3];   // 12345
```

## 向电话号码添加连字符的代码

```csharp
string phoneNumber = "9775551212";
phoneNumber = phoneNumber.Insert(3, "-");
phoneNumber = phoneNumber.Insert(7, "-"); // 977-555-1212
```

## 将日期中的连字符替换为斜杠的代码

```csharp
string date = "12-27-2012";
date = date.Replace("-", "/");    // 12/27/2012
```

## 验证用户输入的两种方法

在第7章中，你学习了如何编写名为IsDecimal的数据验证方法，用于检查用户输入是否包含有效的十进制值。为此，该方法使用TryParse方法尝试将输入字符串转换为十进制数。然后，如果用户输入了任何非数字字符（包括美元符号、百分号和逗号），则返回false值。但是，由于这些字符经常用于格式化数值，因此允许它们出现在数值输入中是合理的。为此，你可以使用类似于图9-8中所示的方法。

本图中的第一个方法是IsDecimal方法的另一个版本，可用于验证十进制输入。使用此方法的优点是它允许用户输入数值格式字符，包括美元符号、百分号、逗号和空格。因此，用户可以输入这些字符，而此方法仍会将输入识别为有效的十进制值。

IsDecimal方法通过使用foreach循环检查输入字符串中的每个字符，以确保它包含0到9之间的数字、小数点或有效的格式字符（$、%、逗号或空格）。如果遇到无效字符，则名为validDecimal的布尔变量被设置为false，break语句结束foreach循环。但是，如果所有字符都有效，则循环继续检查字符是否为小数点。如果是，名为decimalCount的变量将加1。

foreach循环后的if语句检查所有字符是否有效，并且输入中不超过一个小数点。如果两个条件都为真，则该方法向调用方法返回true值。否则，它显示错误消息，将焦点移动到相应的文本框，并返回false值。

由于IsDecimal方法允许用户输入格式字符，因此在尝试将字符串转换为十进制数之前，你需要删除这些字符。为此，你可以使用本图中所示的Strip方法。与IsDecimal方法类似，此方法使用foreach循环检查输入字符串中的每个字符。然后，如果字符是有效格式字符之一，它使用Remove方法从字符串中删除该字符。

本图底部的代码展示了如何调用这两个方法来验证用户在未来值应用程序中输入的每月投资。如你所见，IsDecimal方法被指定为if语句的条件。然后，如果该方法返回true值，将调用Strip方法以删除任何格式字符，并将结果字符串转换为十进制数。

虽然此处显示的代码将防止格式异常的发生，但你应该意识到它不能防止溢出异常。因此，你应该要么捕获此异常，要么提供其他代码来防止其发生。

