

## 7.2.7 对字符串求值

函数 eval 用于对字符串求值。如果字符串包含对函数的调用，则会执行该函数调用。例如，在下面的示例中，字符串 'plot(x)' 被求值为对 plot 函数的调用，并生成图 7.2 中所示的图形。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_242_0.png)

```
>> x = [2 6 3 7];
>> eval('plot(x)')
```

如果用户输入了要使用的图表类型名称，这将很有用。在此示例中，用户选择要用于某些测验成绩的图表类型。用户输入的字符串（在此例中为 'bar'）与字符串 ('x') 连接以创建字符串 'bar(x)'；然后将其作为对 bar 函数的调用求值，如图 7.3 所示。图表类型的名称也用于标题中。

```
>> x = [9 7 10 9];
>> whatplot = input('What type of plot?: ', 's');
>> What type of plot?: bar
>> eval([whatplot '(x)'])
>> title(whatplot)
>> xlabel('Student #')
>> ylabel('Quiz Grade')
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_242_1.png)

### 练习 7.6

创建一个 x 向量。提示用户输入 'sin'、'cos' 或 'tan'，并创建包含该函数作用于 x 的字符串（例如 sin[x] 或 cos[x]）。使用 eval 根据指定函数创建 y 向量。

## 7.3 字符串的“IS”函数

字符串有几个“is”函数，它们返回逻辑真或假。函数 isletter 如果字符串中的每个字符都是字母表中的字母，则返回逻辑真。函数 isspace 如果字符是空白字符，则返回逻辑真。如果将字符串传递给这些函数，它们将对每个元素（换句话说，每个字符）返回逻辑真或假。

```
>> isletter('EK127')
ans =
1 1 0 0 0
```

```
>> isspace('a b')
ans =
0 1 0 0
```

如果向量参数是字符向量（换句话说，是字符串），函数 ischar 将返回逻辑真，否则返回逻辑假。

```
>> vec = 'EK127';
>> ischar(vec)
ans =
1
```

```
>> vec = 3:5;
>> ischar(vec)
ans =
0
```

## 7.4 字符串与数字类型之间的转换

MATLAB 有几个函数可将数字转换为字符串，其中每个字符元素是一个单独的数字，反之亦然。

要将数字转换为字符串，MATLAB 提供了用于整数的 int2str 函数和用于实数的 num2str 函数（也适用于整数）。例如，函数 int2str 将整数 4 转换为字符串 4。

```
>> num = 38;
num =
38
>> s1 = int2str(num)
s1 =
38
>> length(num)
ans =
1
```

```
>> length(s1)
ans =
2
```

变量 num 是一个存储一个数字的标量，而 s1 是一个存储两个字符（3 和 8）的字符串。尽管前两个赋值的结果都是 "38"，但请注意，命令行窗口中数字和字符串的缩进不同。

用于转换实数的 num2str 函数可以以多种方式调用。如果只将实数传递给 num2str 函数，它将创建一个带有四位小数的字符串，这是 MATLAB 显示实数的默认值。还可以指定精度（即位数），也可以传递格式字符串，如下所示：

```
>> str2 = num2str(3.456789)
str2 =
3.4568
>> length(str2)
ans =
6
>> str3 = num2str(3.456789,3)
str3 =
3.46
>> str = num2str(3.456789,'%6.2f')
str =
3.46
```

请注意，在最后一个示例中，MATLAB 删除了字符串中的前导空格。

函数 str2num 执行相反的操作；它获取存储数字的字符串并将其转换为 double 类型：

```
>> num = str2num('123.456')
num =
123.4560
```

如果字符串中包含由空格分隔的数字，str2num 函数将其转换为数字向量（默认类型为 double）。例如，

```
>> mystr = '66 2 111';
>> numvec = str2num(mystr)
numvec =
66   2  111
```

**注意**

这些与 `char` 和 `double` 等函数不同，后者用于在字符与 ASCII 等效值之间进行转换。

```
>> sum(numvec)
ans =
179
```

### 练习 7.7

思考以下表达式和语句序列将返回什么，然后将其输入 MATLAB 以验证结果。

```
isletter('?')
isspace('Oh no!')
str = '12 33';
ischar(str)
v = str2num(str)
ischar(v)
sum(v)
num = 234;
size(num)
num = int2str(num);
size(num)
```

### 快速问题！

假设我们有一个字符串，由一个角度后跟表示角度的 d 或表示弧度的 r 组成。例如，它可能是用户输入的字符串：

```
degrad = input('Enter angle and d/r: ', 's');
```

输入角度和 d/r：54r

我们如何将此字符串分离为角度和字符，然后根据需要使用 sin 或 sind 获取该角度的正弦值（sin 用于弧度，sind 用于角度）？

**答案：** 首先，我们可以将此字符串分为两部分：

```
>> angle = degrad(1:end-1)
angle =
54
>> dorr = degrad(end)
dorr =
r
```

然后，使用 if-else 语句，我们将根据变量 dorr 的值决定使用 sin 还是 sind 函数。假设值为 's'，因此我们想使用 sin。

变量 angle 是一个字符串，因此以下操作将不起作用：

```
>> sin(angle)
??? Function 'sin' is not defined for values
of class 'char'.
>>
```

### 快速问题！—续

相反，我们可以使用 str2num 将字符串转换为数字，或者使用连接创建字符串 'sin(54)'（或变量 angle 的任何值）并将其传递给 eval 函数。

```
>> eval(['sin(' angle ' )'])
ans =
-0.5588
```

```
>> sin(str2num(angle))
ans =
-0.5588
```

完成此任务的完整脚本如代码框所示。

```
% Prompt the user for angle and 'd' for degrees
% or 'r' for radians; print the sine of the angle

% Read in the response as a string and then
% separate the angle and character
dgrad = input('Enter angle and d/r: ', 's');
angle = dgrad(1:end-1);
dorr = dgrad(end);

% Error-check to make sure that user enters 'd' or 'r'
while dorr ~= 'd' && dorr ~= 'r'
    disp('Error: Enter d or r with the angle.')
    dgrad = input('Enter angle and d/r: ', 's');
    angle = dgrad(1:end-1);
    dorr = dgrad(end);
end

% Convert angle to number
anglenum = str2num(angle);
fprintf('The sine of %.1f ', anglenum)
% Choose sin or sind function
if dorr == 'd'
    fprintf('degrees is %.3f.\n', sind(anglenum))
else
    fprintf('radians is %.3f.\n', sin(anglenum))
end
```

```
>> angleDorR
Enter angle and d/r: 3.1r
The sine of 3.1 radians is 0.042.

>> angleDorR
Enter angle and d/r: 53t
Error: Enter d or r with the angle.
Enter angle and d/r: 53d
The sine of 53.0 degrees is 0.799.
```

## 摘要

### 常见陷阱

- 将参数传递给 strfind 时顺序不正确（对 strfind 来说顺序很重要，但对 findstr 则不重要）。
- 混淆 sprintf 和 fprintf。语法相同，但 sprintf 创建字符串，而 fprintf 打印。
- 尝试创建长度不一的字符串向量（最简单的方法是使用 strvcat 或 char，它们会自动用额外空格填充）。
- 使用 strtok 时，忘记返回的第二个参数（字符串的“其余部分”）包含分隔符。
- 将字符串拆分为片段时，忘记将字符串中的数字转换为可用于计算的实际数字。

### 编程风格指南

- 在使用前，修剪存储在矩阵中的字符串的尾随空格。
- 确保使用正确的字符串比较函数；例如，如果希望忽略大小写，请使用 strcmpi。

| strcat | strcmp | date |
| strvcat | strncmp | eval |
| blanks | strcmpi | isspace |
| sprintf | strncmpi | ischar |
| deblank | findstr | int2str |
| strtrim | strfind | num2str |
| upper | strtok | str2num |
| lower | strrep | |

## 练习

- 1. 编写一个函数，接收作为独立字符串的姓名和部门，并创建并返回一个代码，该代码由姓名的前两个字母和部门的最后两个字母组成。代码应为大写字母。例如，

```
>> namedept('Robert', 'Mechanical')
ans =
ROAL
```

- 2. 编写一个函数，生成两个随机整数，每个在 10 到 30 的范围内。然后它将返回一个由两个整数连接而成的字符串；例如，如果随机整数是 11 和 29，则返回的字符串将是 '1129'。

- 3. 编写一个名为 ranlowlet 的函数，返回字母表中的一个随机小写字母。不要内置任何字符的 ASCII 等效值；而是使用内置函数来确定它们（例如，你可能知道 'a' 的 ASCII 等效值是 97，但不要

