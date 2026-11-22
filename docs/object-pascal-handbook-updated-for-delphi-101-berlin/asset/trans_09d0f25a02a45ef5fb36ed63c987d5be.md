

一些其他特殊元素，但从未充分介绍一些核心概念，例如编程语句。

## Simple and Compound Statements

编程指令通常称为*语句*。程序块可以由*多个语句*组成。语句有两种类型：简单语句和复合语句。

当语句不包含任何其他子语句时，称为*简单语句*。简单语句的示例包括赋值语句和过程调用。在Object Pascal中，简单语句由分号*分隔*：

```
X := Y + Z;    // assignment
Randomize;     // procedure call
...
```

要定义*复合语句*，可以在关键字*begin*和*end*之间包含一个或多个语句，它们充当括号。复合语句可以出现在简单Object Pascal语句可以出现的任何位置。这是一个示例：

```
begin
  A := B;
  C := A * 2;
end;
```

复合语句中最后一条语句后的分号（即*end*之前）不是必需的，如下所示：

```
begin
  A := B;
  C := A * 2
end;
```

两个版本都正确。第一个版本有一个无用（但无害）的尾随分号。这个分号实际上是一个空语句或空语句；也就是说，一条没有代码的语句。这与许多其他编程语言（例如基于C语法的语言）有显著不同，在这些语言中，分号是语句*终止符*（而不是分隔符），并且始终需要在语句末尾。

请注意，有时空语句可以专门用于循环内部或其他特定情况，代替实际语句，如下所示：

```
while condition_with_side_effect do
  ; // null or empty statement
```

尽管这些尾随分号没有任何作用，但大多数开发者倾向于使用它们，我也建议你这样做。有时在写了几行代码后，你可能想再添加一条语句。如果缺少最后的分号，你需要记住添加它，因此最好一开始就添加它。正如我们马上就会看到，添加额外分号的这条规则有一个例外，即当下一个元素是条件语句中的else语句时。

## The If Statement

条件语句用于根据特定测试（或条件）执行其包含的语句之一或都不执行。条件语句有两种基本形式：`if`语句和`case`语句。

`if`语句可用于仅在满足特定条件时执行语句（`if-then`），或在两个不同的替代方案之间进行选择（`if-then-else`）。条件由布尔表达式定义。

一个名为`ifTest`的简单Object Pascal示例将演示如何编写条件语句。在这个程序中，我们将使用复选框获取用户输入，通过读取其`IsChecked`属性（并将其存储到临时变量中，虽然这并非严格要求，因为你可以直接在条件表达式中检查属性值）：

```
var
  ischecked: Boolean;
begin
  ischecked := Checkbox1.IsChecked;
  if ischecked then
    Show ('Checkbox is checked');
```

如果复选框被选中，程序将显示一条简单消息。否则什么都不会发生。相比之下，使用C语言语法的相同语句将如下所示（其中条件表达式`must`必须用括号括起来）：

```
if (ischecked)
  Show ('Checkbox is checked');
```

一些其他语言具有`endif`元素的概念，允许你编写多个语句，而在Object Pascal语法中，条件语句默认是单个语句。你使用`begin-end`块来执行多个语句作为同一条件的一部分。

如果你想根据条件执行不同的操作，可以使用if-then-else语句（在这种情况下，我使用直接表达式来读取复选框状态）：

```
// if-then-else statement
if CheckBox1.IsChecked then
  Show('Checkbox is checked')
else
  Show ('Checkbox is not checked');
```

请注意，你不能在第一条语句后和else关键字之前放置分号，否则编译器会报语法错误。原因是if-then-else语句是单个语句，因此你不能在其中间放置分号。

if语句可以非常复杂。条件可以转换成一系列条件（使用and、or和not布尔运算符），或者if语句可以嵌套第二个if语句。除了嵌套if语句外，当有多个不同条件时，通常会有连续的if-then-else-if-then语句。你可以继续链接任意数量的这些else-if条件。

IfTest应用程序项目的第三个按钮演示了这些场景，使用编辑框的第一个字符（可能缺失，因此需要外部测试）作为输入：

```
var
achar: Char;
begin
  // multiple nested if statements
  if Edit1.Text.Length > 0 then
  begin
    achar := Edit1.Text.Chars[0];
    // checks for a lowercase char (two conditions)
    if (achar >= 'a') and (achar <= 'z') then
      Show ('char is lowercase');
    // follow up conditions
    if achar = chr(47) then
      Show ('char is lower symbol1')
    else if (achar > '0') and (achar <= '9') then
      Show ('char is a number')
    else
      Show ('char is not a number or lower symbol');
  end;
```

仔细查看代码并运行程序，看看你是否理解它（并尝试编写类似的程序以了解更多）。你可以考虑更多选项和布尔表达式，并增加这个小示例的复杂性，进行任何你喜欢的测试。

## Case Statements

如果你的`if`语句变得非常复杂，有时可以用`case`语句替换它们。`case`语句由用于选择值的表达式和可能值列表或值范围组成。这些值是常数，必须是唯一的且为序数类型。最终，可以有一个`else`语句，如果你指定的任何值都不与选择器的值对应，则执行该语句。虽然没有特定的`endcase`语句，但`case`始终由`end`终止（在这种情况下，它不是块终止符，因为没有匹配的`begin`）。

**注意** 创建case语句需要枚举值。基于字符串值的case语句目前不允许。在这种情况下，你需要使用`if`语句或不同的数据结构，如字典（如我在书中第14章所示）。

这是一个示例（`CaseTest`项目的一部分），它使用在NumberBox控件（数值输入控件）中输入的数字的整数部分作为输入：

```
var
  number : Integer;
  aText: string;
begin
  number := Trunc(NumberBox1.Value);
  case number of
    1: aText := 'one';
    2: aText := 'Two';
    3: aText := 'Three';
  end;
  if aText <> '' then
    Show(aText)
```

另一个示例是之前复杂`if`语句的扩展，转换为`case`测试中的多个不同条件：

```
case achar of
  '+': aText := 'Plus sign';
  '-': aText := 'Minus sign';
  '*', '/': aText := 'Multiplication or division';
  '0'..'9': aText := 'Number';
  'a'..'z': aText := 'Lowercase character';
  'A'..'Z': aText := 'Uppercase character';
  #12032..#12255: aText := 'Kanji Radical';
else
  aText := 'Other character: ' + achar;
end;
```

**注意** 如前面的代码片段所示，值范围使用与子范围数据类型相同的语法定义。相反，单个分支的多个值由逗号分隔。对于康熙部首部分，我使用数值而不是实际字符，因为IDE编辑器使用的大多数固定大小字体无法正确显示诸如（该组的第一个元素）之类的符号。

包含else部分被认为是良好实践，以指示未定义或意外条件。Object Pascal中的case语句选择一个执行路径，它不会将自身定位在入口点。换句话说，它将执行所选值冒号后的语句或块，并跳转到case之后的下一条语句。

这与C语言（及其某些派生语言）非常不同，后者将switch语句的分支视为入口点，并将执行所有后续语句，除非你特别使用break请求（尽管这是Java和C#在其实现中实际不同的特定场景）。C语言语法如下所示：

```
switch (achar) {
    case '+': Text = "plus sign"; break;
    case '-': Text = "minus sign"; break;
    ...
    default: Text = "unknown"; break;
}
```

## The For Loop

Object Pascal语言具有大多数编程语言的典型重复或循环语句，包括for、while和repeat语句，以及更现代的for-in（或for-each）循环。如果你使用过其他编程语言，这些循环大多会很熟悉，因此我将简要介绍它们（指出与其他语言的关键区别）。

Object Pascal中的for循环严格基于计数器，每次执行循环时计数器可以递增或递减。这是一个用于计算前十个数字之和的for循环简单示例（ForTest演示的一部分）：

```
var Total, I: Integer;
begin
  Total := 0;
  for I := 1 to 10 do
    Total := Total + I;
```

