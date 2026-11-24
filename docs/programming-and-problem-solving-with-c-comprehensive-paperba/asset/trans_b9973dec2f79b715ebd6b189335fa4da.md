
你可能偶尔会选择包含其他信息。通常，用空行将行内注释包围起来是个好主意，以使其突出。例如：

```cpp
// Prepare file for reading
scoreFile.open("scores.dat");
// Get data
scoreFile >> test1 >> weight1;
scoreFile >> test2 >> weight2;
scoreFile >> test3 >> weight3;
// Print heading
cout << "Test Score Weight" << endl;
```

即使不使用注释，也可以在代码中你希望强调的任何逻辑断点处插入空行。

边栏注释出现在可执行语句的右侧，用于阐明语句的目的。边栏注释通常只是设计最低层级的伪语句。如果复杂的 C++ 语句需要一些解释，则应将伪代码语句写在 C++ 语句的右侧。例如：

```cpp
while (file1 && file2) // While neither file is empty...
{
    :
}
```

除了我们讨论过的四种主要注释类型外，还有一些杂项注释我们应该提及。在主函数之后，我们建议在每个函数前后的注释中使用一行星号（或破折号、等号或……），以帮助其突出。例如：

```cpp
//********************************************************************************
void PrintSecondHeading()
{
    :
}
//********************************************************************************
```

在本文中，我们使用 C++ 的替代注释形式

```cpp
/* Some comment */
```

来记录函数每个参数的信息流：

```cpp
void GetData( /* out */ int age, // Patient's age
             /* out */ int weight ) // Patient's weight
{
    :
}
```

```cpp
void Print( /* in */ float val, // Value to be printed
/* inout */ int& count ) // Number of lines printed
{
 :
} // so far
```

（第 8 章描述了将每个参数标记为 /* in */、/* out */ 或 /* inout */ 的目的。）

程序员有时会在块（复合语句）的右花括号后放置注释，以指示该块属于哪个控制结构：

```cpp
while (num >= 0)
{
 :
 if (num == 25)
 {
 } // if
} // while
```

以这种方式附加注释可以帮助澄清代码并帮助调试不匹配的花括号。

## F.3 标识符

在为程序中的数据项或函数选择名称时，最重要的考虑是名称应尽可能多地传达有关数据项是什么或函数做什么的信息。名称在其使用的上下文中也应具有可读性。例如，以下名称传达相同的信息，但一个比另一个更可读：

```
datofInvc invoiceDate
```

类型、常量和变量的标识符应为名词，而 void 函数（不返回值的函数）的名称应为祈使动词或包含祈使动词的短语。由于值返回函数的调用方式，其名称应为名词或偶尔为形容词。

| 变量 | address, price, radius, monthNumber |
|------|-------------------------------------|
| 常量 | PI, TAX_RATE, STRING_LENGTH, ARRAY_SIZE |
| 数据类型 | NameType, CarMakes, RoomLists, Hours |
| Void 函数 | GetData, ClearTable, PrintBarChart |
| 值返回函数 | CubeRoot, Greatest, Color, Areaof, IsEmpty |

虽然标识符可以是一系列单词，但非常长的标识符会变得相当乏味，并可能使程序难以阅读。

设计标识符的最佳方法是尝试编写不同的名称，直到达到一个可以接受的折中方案——然后在声明旁边编写一条特别有信息量的声明注释。

大小写是选择标识符时的另一个考虑因素。C++ 是区分大小写的语言；也就是说，大写字母和小写字母是不同的。不同的程序员使用不同的标识符大小写约定。在本文中，我们以小写字母开头每个变量名，并将每个连续英文单词的首字母大写。我们以大写字母开头每个函数名和数据类型名，同样，将每个连续英文单词的首字母大写。对于命名常量，我们将整个标识符大写，并用下划线 (_) 分隔连续的英文单词。但是，请记住，C++ 保留字（如 `main`、`if` 和 `while`）始终是小写字母，如果大小写不同，编译器将无法识别它们。

## F.4 格式化行和表达式

C++ 允许你在语句中间断开并继续到下一行。（但是，你不能在标识符、字面常量或字符串的中间拆分行。）当必须拆分行时，选择一个逻辑且可读的断点很重要。比较以下代码片段的可读性。

```cpp
cout << "For a radius of " << radius << " the diameter of the cir"
     << "cle is " << diameter << endl;
cout << "For a radius of " << radius
     << " the diameter of the circle is " << diameter << endl;
```

当必须将表达式拆分为多行时，请尝试以运算符结束每一行。另外，尝试利用表达式中的任何重复模式。例如，

```cpp
meanOfMaxima = (Maximum(set1Value1, set1Value2, set1Value3) +
                 Maximum(set2Value1, set2Value2, set2Value3) +
                 Maximum(set3Value1, set3Value2, set3Value3)) / 3.0;
```

编写表达式时，还要记住空格可以提高可读性。通常，你应该在 = 运算符和大多数其他运算符的两侧各包含一个空格。偶尔，会省略空格以强调操作执行的顺序。以下是一些示例：

```cpp
if (x > y + z)
    maximum = x + y;
else
    maximum = y + z;
hypotenuse = sqrt(a*a + b*b);
```

## F.5 缩进

程序中缩进语句的目的是为读者提供视觉提示，并使程序更易于调试。当程序缩进得当时，语句的分组方式一目了然。比较以下两个程序片段：

```
while (count <= 10)             while (count <= 10)
{                               {
    cin >> num;                     cin >> num;
    if (num == 0)                   if (num == 0)
    {                               {
        count++;                        count++;
        num = 1;                        num = 1;
    }                               }
    cout << num << endl;            cout << num << endl;
    cout << count << endl;          cout << count << endl;
}                               }
```

在本文中，基本规则是每个嵌套或较低级别的项目缩进四个空格。此规则的例外是参数声明和跨两行或多行的语句。缩进四个空格是个人偏好的问题。有些人喜欢缩进三个、五个甚至超过五个空格。

在本书中，我们缩进函数的整个主体。此外，一般来说，作为另一语句一部分的任何语句都应缩进。例如，If-Then-Else 包含两部分，即 then 子句和 else 子句。两个子句内的语句都比 If-Then-Else 语句的开头缩进四个空格。If-Then 语句的缩进方式与 If-Then-Else 相同，只是没有 else 子句。以下是 If-Then-Else 和 If-Then 的示例：

```cpp
if (sex == MALE)
{
    maleSalary = maleSalary + salary;
    maleCount++;
}
else
    femaleSalary = femaleSalary + salary;

if (count > 0)
    average = total / count;
```

对于形成广义多分支的嵌套 If-Then-Else 语句（即第 5 章中描述的 If-Then-Else-if），文本中使用一种特殊的缩进样式。以下是一个示例：

```cpp
if (month == JANUARY)
    monthNumber = 1;
else if (month == FEBRUARY)
    monthNumber = 2;
else if (month == MARCH)
    monthNumber = 3;
else if (month == APRIL)
    :
else
    monthNumber = 12;
```

其余的 C++ 语句都遵循前面提到的基本缩进准则。作为参考，以下是每个语句的示例。

```cpp
while (count <= 10)
{
    cin >> value;
    sum = sum + value;
    count++;
}
```

```cpp
do
{
    GetAnswer(letter);
    PutAnswer(letter);
} while (letter != 'N');
```

```cpp
for (count = 1; count <= numSales; count++)
    cout << '*';
```
