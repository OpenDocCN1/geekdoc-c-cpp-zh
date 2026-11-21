

>> x = [9 7 10 9];
>> whatplot = input('What type of plot? : ', 's');
What type of plot?: bar
>> eval([whatplot '('x')'])
>> title(whatplot)
>> xlabel('Student #')
>> ylabel('Quiz Grade')

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_245_0.png)

图 7.2 传递给 eval 函数的图表类型

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_245_1.png)

图 7.3 用户输入的图表类型

### 练习 7.6

创建一个 x 向量。提示用户输入 'sin'、'cos' 或 'tan'，并创建包含该函数作用于 x 的字符串（例如，'sin(x)' 或 'cos(x)'）。使用 eval 根据指定函数创建 y 向量。

eval 函数非常强大，但通常避免使用它更高效。

## 7.3 字符串的“IS”函数

字符串有几个“is”函数，它们返回逻辑真或假。函数 isletter 如果字符串中的每个字符是字母表中的字母则返回逻辑真，否则返回逻辑假。函数 isspace 如果每个字符是空白字符则返回逻辑真。

```
>> isletter('EK127')
ans =
 1  1  0  0  0
>> isspace('a b')
ans =
 0  1  0  0
```

如果向量参数是字符向量（换句话说就是字符串），函数 ischar 将返回逻辑真，否则返回逻辑假。

```
>> vec = 'EK127';
>> ischar(vec)
ans =
 1
>> vec = 3:5;
>> ischar(vec)
ans =
 0
```

## 7.4 字符串与数字类型之间的转换

MATLAB 有几个函数可以将数字转换为字符串，其中每个字符元素是一个单独的数字，反之亦然。

> 注意
> 这些与 char 和 double 等函数不同，后者将字符转换为 ASCII 等效值，反之亦然。

要将数字转换为字符串，MATLAB 提供了用于整数的 int2str 函数和用于实数的 num2str 函数（也适用于整数）。例如，函数 int2str 将整数 38 转换为字符串 '38'。

```
>> num = 38;
num =
   38
```

```
>> s1 = int2str(num)
s1 =
38
>> length(num)
ans =
   1
>> length(s1)
ans =
   2
```

变量 num 是一个存储一个数字的标量，而 s1 是一个存储两个字符 '3' 和 '8' 的字符串。

尽管前两个赋值的结果都是 "38"，但请注意，命令行窗口中数字和字符串的缩进不同。

num2str 函数用于转换实数，可以以多种方式调用。如果只将实数传递给 num2str 函数，它将创建一个带有四位小数的字符串，这是 MATLAB 显示实数的默认值。还可以指定精度（即位数），也可以传递格式字符串，如下所示：

```
>> str2 = num2str(3.456789)
str2 =
3.4568
>> length(str2)
ans =
   6
```

```
>> str3 = num2str(3.456789,3)
str3 =
3.46
```

```
>> str = num2str(3.456789, '%6.2f')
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

如果存在一个由空格分隔的数字字符串，str2num 函数将其转换为数字向量（默认类型为 double）。例如，

```
>> mystr = '66.2 111';
>> numvec = str2num(mystr)
numvec =
   66.2 111
>> sum(numvec)
ans =
   179
```

一般来说，str2double 函数比 str2num 更好，但它只能在传递标量时使用；例如，对于上面的变量 mystr 就不起作用。

### 练习 7.7

思考以下表达式和语句序列将返回什么，然后将它们输入 MATLAB 以验证您的结果。

```
vec = 'yes or no';
isspace(vec)
all(isspace(vec)) ~= isspace(vec)
ischar(vec)
nums = [33 1.5];
num2str(nums)
nv = num2str(nums)
sum(nums)
```

### 快速问题！

假设我们有一个字符串，由一个角度后跟表示角度的 'd' 或表示弧度的 'r' 组成。例如，它可能是用户输入的字符串。

```
degrad = input('Enter angle and d/r: ', 's');
```

Enter angle and d/r: 54r

我们如何将字符串分离为角度和字符，然后根据情况使用 sin 或 sind 获取该角度的正弦值（sin 用于弧度，sind 用于角度）？

### 答案

首先，我们可以将此字符串分为两部分：

```
>> angle = degrad(1:end-1)
angle =
   54
>> dorr = degrad(end)
dorr =
r
```

### 快速问题！续

然后，使用 **if-else** 语句，我们将根据变量 `dorr` 的值决定使用 **sin** 还是 **sind** 函数。假设值为 'r'，因此我们想使用 **sind**。变量 `angle` 是一个字符串，因此以下操作不会起作用：

```
>> sind(angle)
Undefined function 'sind' for input arguments of type 'char'.
```

相反，我们可以使用 **str2double** 将字符串转换为数字。下面给出了完成此操作的完整脚本。

```
angleDorr.m
% Prompt the user for angle and 'd' for degrees
% or 'r' for radians; print the sine of the angle
% Read in the response as a string and then
% separate the angle and character
degrad = input('Enter angle and d/r: ', 's');
angle = degrad(1:end-1);
dorr = degrad(end);
% Error-check to make sure user enters 'd' or 'r'
while dorr ~= 'd' && dorr ~= 'r'
    disp('Error! Enter d or r with the angle. ')
    degrad = input('Enter angle and d/r: ', 's');
    angle = degrad(1:end-1);
    dorr = degrad(end);
end
% Convert angle to number
anglenum = str2double(angle);
fprintf('The sine of %.1f ', anglenum)
% Choose sin or sind function
if dorr == 'd'
    fprintf('degrees is %.3f\n', sind(anglenum))
else
    fprintf('radians is %.3f\n', sin(anglenum))
end
```

```
>> angleDorr
Enter angle and d/r: 3.1r
The sine of 3.1 radians is 0.042.
```

```
>> angleDorr
Enter angle and d/r: 53t
Error! Enter d or r with the angle.
Enter angle and d/r: 53d
The sine of 53.0 degrees is 0.799.
```

## 探索其他有趣的功能

- 在许多查找和替换函数中，可以指定使用 *正则表达式* 的搜索模式。使用 `help` 了解这些模式。
- 探索 `sscanf` 函数，它从字符串中读取数据。
- 探索 `strjust` 函数，它对字符串进行对齐。
- 探索 `mat2str` 函数，用于从矩阵转换为字符串。
- 探索 `isstrprop` 函数，它检查字符串属性。
- 调查为什么使用字符串比较函数来比较字符串，而不是使用相等运算符。

## 摘要

## 常见陷阱

- 将参数以错误顺序传递给 `strfind`。
- 尝试使用 `==` 比较字符串相等，而不是使用 `strcmp` 函数（及其变体）。
- 混淆 `sprintf` 和 `fprintf`。语法相同，但 `sprintf` 创建字符串，而 `fprintf` 打印。
- 尝试创建长度不一的字符串向量（最简单的方法是使用 `char`，它会自动用额外空格填充）。
- 忘记使用 `strtok` 时，返回的第二个参数（字符串的“其余部分”）包含分隔符。
- 将字符串拆分为片段时，忘记将字符串中的数字转换为可用于计算的实际数字。

## 编程风格指南

- 在使用前，修剪存储在矩阵中的字符串的尾随空格。
- 确保使用正确的字符串比较函数，例如，如果希望忽略大小写，则使用 `strcmpi`。

| strcat | lower | strrep | ischar |
| :--- | :--- | :--- | :--- |
| blanks | strcmp | strtok | int2str |
| sprintf | strncmp | date | num2str |
| deblank | strcmpi | eval | str2num |
| strtrim | strcmpi | isletter | str2double |
| upper | strfind | isspace | |

## 练习

1. 编写一个函数 `randletter`，返回字母表中的一个随机小写字母。不要将任何字符的 ASCII 等效值硬编码；而是使用内置函数来确定它们（例如，您可能知道 'a' 的 ASCII 等效值是 97，但不要在函数中使用 97；使用一个会返回该值的内置函数）。

2. 文件名应采用 `filename.ext` 的形式。编写一个函数，判断字符串是否为“名称 + 点 + 三个字符扩展名”的形式。如果是该形式，函数应返回表示 **逻辑真** 的 1，否则返回表示 **false** 的 0。

3. 以下脚本调用函数 `getstr`，提示用户输入字符串，并进行错误检查，直到用户输入内容（如果用户仅按回车键而不输入其他字符，就会发生错误）。然后脚本打印字符串的长度。编写 `getstr` 函数。

```
thestring = getstr();
fprintf('Thank you, your string is %d characters long\n', ...
length(thestring))
```

4. 编写一个脚本，在循环中提示用户输入四个课程编号。每个都是长度为 5、形式为 'CSI101' 的字符串。这些字符串将存储在字符矩阵中。

5. 编写一个函数，接收两个字符串作为输入参数，并返回一个字符矩阵，将两个字符串放在不同的行中。不要使用 `char` 函数来完成此操作，函数应根据需要用额外空格填充，并使用方括号创建矩阵。

6. 编写一个函数，生成两个随机整数，每个都在 10 到 30 的闭区间内。然后返回一个由两个整数连接而成的字符串（例如，如果随机整数是 11 和 29，则返回的字符串将是 '1129'）。

7. 编写一个脚本，创建 x 和 y 向量。然后，它会询问用户颜色（'red'、'blue' 或 'green'）和图样式（圆圈或星形）。然后它将创建一个字符串 `pstr`，包含颜色和图样式，以便对 `plot` 函数的调用为：`plot(x,y,pstr)`。例如，如果用户输入 'blue' 和 '*'，变量 `pstr` 将包含 'b*'。

8. 假设您有以下函数，且尚未调用它。

```
function strfunc(instr)
persistent mystr
if isempty(mystr)
    mystr = '';
end
mystr = strcat(instr,mystr);
fprintf('The string is %s\n',mystr)
end

