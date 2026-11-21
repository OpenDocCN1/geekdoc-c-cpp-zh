

## 6.5 调试技巧

计算机程序中的任何错误都称为 _缺陷_。该术语被认为起源于20世纪40年代，当时发现早期计算机的一个问题是由计算机电路中的一只飞蛾引起的！查找程序中的错误并纠正它们的过程仍然称为 _调试_。

如我们所见，checkcode 函数可用于帮助查找脚本和函数文件中的错误或潜在问题。

### 6.5.1 错误类型

程序中可能出现几种不同类型的错误，分为 _语法错误_、_运行时错误_ 和 _逻辑错误_ 三类。

语法错误是使用语言时的错误。语法错误的示例包括缺少逗号或引号，或拼错单词。MATLAB 本身会标记语法错误并给出错误消息。例如，以下字符串缺少结束引号：

```
>> mystr = 'how are you;
mystr = 'how are you;
|
Error: A MATLAB string constant is not terminated properly.
```

如果在编辑器中编写脚本或函数时出现此类错误，编辑器会将其标记出来。

另一个常见错误是变量名拼写错误；MATLAB 也会捕获此错误。较新版本的 MATLAB 通常可以为您纠正此问题，如下所示：

```
>> value = 5;
>> newvalue = valu + 3;
Undefined function or variable 'valu'.

Did you mean:
>> newvalue = value + 3;
```

运行时（或执行时）错误在脚本或函数执行时被发现。在大多数语言中，运行时错误的示例是尝试除以零。然而，在 MATLAB 中，这将返回常数 Inf。另一个示例是尝试引用数组中不存在的元素。

```
runtimeEx.m

% This script shows an execution-time error
vec = 3:5;
for i = 1:4
    disp(vec(i))
end
```

前面的脚本用三个元素初始化一个向量，但随后尝试引用第四个元素。运行它会打印向量中的三个元素，然后在尝试引用第四个元素时生成错误消息。请注意，MATLAB 会给出错误说明，并给出脚本中发生错误的行号。

```
>> runtimex
3
4
5
Attempted to access vec(4); index out of bounds because numel(vec)=3.
Error in runtimex (line 6)
disp(vec(i))
```

逻辑错误更难定位，因为它们不会产生任何错误消息。逻辑错误是程序员推理中的错误，而不是编程语言的错误。逻辑错误的示例是将英寸转换为厘米时除以 2.54 而不是乘以 2.54。打印或返回的结果将不正确，但这可能不明显。

所有程序都应具有健壮性，并且应尽可能预见潜在错误并防范它们。例如，每当程序有输入时，程序应进行错误检查并确保输入在正确的值范围内。此外，在除法之前，应检查任何分母以确保其不为零。

尽管采取了最好的预防措施，程序中仍难免会有错误。

### 6.5.2 跟踪

很多时候，当程序包含循环和/或选择语句且运行不正常时，在调试过程中知道确切执行了哪些语句非常有用。例如，以下函数尝试在传递给它的参数在 3 到 6 范围内时显示“in middle of range”，否则显示“Out of range”。

```
testifelse.m
function testifelse(x)
% testifelse will test the debugger
% Format: testifelse(Number)
if 3 < x < 6
    disp('In middle of range')
else
    disp('Out of range')
end
end
```

然而，它似乎对所有 x 值都打印“In middle of range”：

```
>> testifelse(4)
In middle of range
>> testifelse(7)
In middle of range
>> testifelse(-2)
In middle of range
```

跟踪函数流程（即跟踪）的一种方法是使用 echo 函数。echo 函数是一个开关，会在执行每条语句时显示该语句，以及代码的结果。对于脚本，只需键入 echo 即可，但对于函数，必须指定函数名。例如，一般形式为：

```
echo functionname on/off
```

对于 testifelse 函数，可以这样调用：

```
>> echo testifelse on
>> testifelse(-2)
>> This function will test the debugger
if 3 < k < 6
    disp('In middle of range')
In middle of range
end
```

从这个结果可以看出，if 子句的操作已被执行。

### 6.5.3 编辑器/调试器

MATLAB 具有许多有用的调试函数，并且还可以通过其编辑器进行调试，该编辑器更准确地称为编辑器/调试器。

在命令行窗口的提示符下键入 help debug 将显示一些调试函数。此外，在帮助文档中，在搜索文档中键入“debugging”将显示有关调试过程的基本信息。

可以在前面的示例中看到，if 子句的操作已被执行并打印了“In middle of range”，但仅凭此无法确定原因。在文件（脚本或函数）中设置断点有几种方法，以便检查变量或表达式。这些操作可以通过编辑器/调试器完成，也可以在命令行窗口中键入命令。例如，以下 dbstop 命令将在此函数的第六行（即 if 子句的操作）设置断点，从而允许在执行的该点检查变量和/或表达式的值。函数 dbcont 可用于继续执行，dbquit 可用于退出调试模式。请注意，在调试模式下，提示符变为 K>>。

```
>> dbstop testifelse 6
>> testifelse(-2)
5
 disp('In middle of range')
K>> x
x =
-2
-2 < x
K>> 3 < x
ans =
0
K>> 3 < x < 6
ans =
1
K>> dbcont
In middle of range
end
>>
```

通过键入表达式 3 < x 然后 3 < x < 6，我们可以确定表达式 3 < x 将返回 0 或 1。0 和 1 都小于 6，因此无论 x 的值如何，该表达式始终为真！一旦进入调试模式，可以使用 dbstep 逐行执行其余代码，而不是使用 dbcont 继续执行。

还可以通过编辑器设置和清除断点。当文件在编辑器中打开时，左侧行号与代码行之间是一条细灰色条，即断点巷道。在其中，可执行代码行旁边有下划线标记（与注释等相反）。在巷道中单击某行旁边的鼠标将在该行创建断点（然后单击表示断点的红点将清除它）。

### 实践 6.7

以下脚本在多个方面都是糟糕的代码。首先使用 checkcode 检查潜在问题，然后使用本节描述的技术设置断点并检查变量值。

```
debugthis.m
for i = 1:5
  i = 3;
  disp(i)
end
for j = 2:4
  vec(j) = j
end
```

### 6.5.4 函数桩

另一种常见的调试技术是使用函数桩。函数桩是一个占位符，用于在特定函数尚未编写时使脚本能够工作。例如，程序员可能从一个脚本主程序开始，该程序由调用三个完成所有任务的函数组成。

```
mainscript.m
% This program gets values for x and y, and
% calculates and prints z
[x, y] = getvals;
z = calcz(x,y);
printall(x,y,z)
```

然而，这三个函数尚未编写，因此放置了函数桩，以便脚本可以执行和测试。函数桩由正确的函数标头组成，后跟对函数最终将执行操作的模拟。例如，前两个函数为输出参数放置任意值，最后一个函数执行打印操作。

```
getvals.m
function [x, y] = getvals
x = 33;
y = 11;
end
```

```
calcz.m
function z = calcz(x,y)
z = 2.2;
end
```

```
printall.m
function printall(x,y,z)
disp(x)
disp(y)
disp(z)
end
```

然后，可以逐个编写和调试函数。使用此方法编写可工作的程序比试图一次性编写所有内容要容易得多——然后，当发生错误时，不总是容易确定问题所在！

