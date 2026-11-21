

```
pracfn.m
function pracfn
persistent count
if isempty(count)
    count = 0;
end
count = count + 1;
fprintf('This function has been called %d times.\n',count)
```

```
printstuff.m
function printstuff
answer = 33;
fprintf('Answer is %d\n',answer)
fprintf('Answer is %d\n',answer)
```

38. 假设有一个矩阵变量 mat，如下示例所示：

```
mat =
4 2 4 3 2
1 3 1 0 5
2 4 4 0 2
```

以下 for 循环：

```
[ r c ] = size( mat ) ;
for i = 1:r
    sumprint( mat( i,: ) )
end
```

打印以下结果：

```
The sum is now 15
The sum is now 25
The sum is now 37
```

编写函数 sumprint。

## 字符串操作

- **关键术语**
- 字符串 前导空格 字符串连接
- 子字符串 尾随空格 分隔符
- 控制字符 字符向量 标记
- 空白字符 空字符串

- **目录**
- 7.1 创建字符串变量 ......... 215
- 7.2 字符串操作 ............. 218
- 7.3 字符串的 "Is" 函数 ...... 234
- 7.4 字符串与数字类型之间的转换 ......... 234

MATLAB® 软件中的 **字符串** 由任意数量的字符组成，并包含在单引号中。实际上，字符串是向量，其中每个元素都是一个单字符，这意味着我们已经看到的许多向量操作和函数也适用于字符串。

MATLAB 还拥有许多专门用于操作字符串的内置函数。在某些情况下，字符串包含数字，将字符串转换为数字或反之亦然非常有用；MATLAB 也有相应的函数可以实现这一点。

字符串有许多应用，即使在以数值为主的领域也是如此。例如，当数据文件由数字和字符的组合构成时，通常需要将文件中的每一行读取为字符串，将字符串拆分为若干部分，并将包含数字的部分转换为可用于计算的数值变量。本章将介绍为此所需的字符串操作技术，并在第 9 章中演示文件输入/输出应用。

### 7.1 创建字符串变量

字符串由任意数量的字符组成（可能没有字符）。以下是字符串示例：

```
''
'x'
'cat'
'Hello there'
'123'
```

一个 *子字符串* 是字符串的子集或部分。例如，'there' 是字符串 'Hello there' 中的一个子字符串。

字符包括字母、数字、标点符号、空白和控制字符。控制字符是无法打印但可完成某项任务的字符（例如，退格或制表符）。*空白字符* 包括空格、制表符、换行符（将光标移至下一行）和回车符（将光标移至当前行开头）。*前导空格* 是字符串开头的空格，例如，' hello'，*尾随空格* 是字符串末尾的空格。

创建字符串变量有多种方法。一种是使用赋值语句：

```
>>> word = 'cat';
```

另一种方法是读取到字符串变量中。回顾一下，使用 *input* 函数读取到字符串变量时，必须包含第二个参数 's'：

```
>>> strvar = input('Enter a string: ', 's')
Enter a string: xyzabc
strvar =
xyzabc
```

如果用户输入了前导或尾随空格，这些空格将存储在字符串中。例如，在以下情况中，用户输入了四个空格，然后输入了 'xyz'：

```
>>> s = input('Enter a string: ', 's')
Enter a string:  xyz
s =
xyz
```

### 7.1.1 字符串作为向量

字符串被视为 *字符向量*，换句话说，是一个每个元素都是单字符的向量，因此可以执行许多向量操作。例如，可以使用 *length* 函数查找字符串中的字符数：

> **注意** *空字符串*（长度为 0）与仅包含一个空格的字符串（长度为 1）之间存在区别。

```
>>> length('cat')
ans =
3
```

```
>>> length(' ')
ans =
1
```

```
>> length('')
ans =
0
```

表达式可以引用单个元素（字符串中的一个字符）、字符串的子集或字符串的转置：

```
>> mystr = 'Hi',
>> mystr(1)
ans =
H
```

```
>> mystr'
ans =
H
i
```

```
>> sent = 'Hello there ';
>> length(sent)
ans =
11
```

```
>> sent(4:8)
ans =
lo th
```

可以创建一个字符矩阵，其中每一行都是字符串。它被创建为字符串的列向量，但最终结果是一个每个元素都是字符的矩阵：

```
>> wordmat = ['Hello'; 'Howdy']
wordmat =
Hello
Howdy
```

```
>> size(wordmat)
ans =
2 5
```

这创建了一个 2 x 5 的字符矩阵。

使用字符矩阵，我们可以引用单个元素（即一个字符）或单个行（即其中一个字符串）：

```
>> wordmat(2,4)
ans =
d
```

```
>> wordmat(1,:)
ans =
Hello
```

> **注意**
> 字符串中的空格是字符串内的有效字符。

由于矩阵中的行必须始终具有相同的长度，较短的字符串必须用空格填充，以便所有字符串长度相同；否则将发生错误。

```
>> greetmat = ['Hello '; 'Goodbye']
??? Error using ==> vertcat
CAT arguments dimensions are not consistent.

>> greetmat = ['Hello '; 'Goodbye']
greetmat =
Hello
Goodbye
>> size(greetmat)
ans =
     2     7
```

### 练习 7.1

提示用户输入一个字符串，打印字符串的长度以及字符串中的最后一个字符。确保无论用户输入什么，此功能都能正常工作。

### 7.2 字符串操作

MATLAB 拥有许多用于处理字符串的内置函数。这里将描述一些执行最常见操作的字符串操作函数。

### 7.2.1 连接

字符串连接是指将字符串连接在一起。当然，由于字符串只是字符向量，连接向量的方法也适用于字符串。例如，要从两个字符串创建一个长字符串，可以将它们放在方括号中进行连接：

```
>> first = 'Bird';
>> last = 'house';
>> [first last]
ans =
Birdhouse
```

函数 strcat 执行水平连接，意味着它从输入中创建一个更长的字符串。

```
>> first = 'Bird';
>> last = 'house';
>> strcat(first,last)
ans =
Birdhouse
```

然而，如果字符串中有前导或尾随空格，这两种连接方法之间存在差异。使用方括号的方法会连接字符串，包括所有前导和尾随空格。

```
>> str1 = 'xxx ';
>> str2 = ' yyy';
>> [str1 str2]
ans =
xxx   yyy
>> length(ans)
ans =
12
```

然而，strcat 函数会在连接前从字符串中删除尾随空格（但不删除前导空格）。请注意，在这些示例中，str1 的尾随空格被删除，但 str2 的前导空格未被删除。

```
>> strcat(str1,str2)
ans =
xxx   yyy
>> length(ans)
ans =
9
>> strcat(str2,str1)
ans =
yyyxxx
>> length(ans)
ans =
9
```

函数 strvcat 执行垂直连接，意味着它会创建一个字符串列向量（换句话说，就是一个字符矩阵）。

```
>> strvcat(first,last)
ans =
Bird
house
>> size(ans)
ans =
2   5
```

请注意，strvcat 会自动用额外的尾随空格填充，在此示例中是为了使两个字符串长度均为 5。

### 7.2.2 创建自定义字符串

有几个内置函数可用于创建自定义字符串，包括 blanks 和 sprintf。

blanks 函数将创建一个由 n 个空格字符组成的字符串（这些空格有点难以看见!!）。但是，在 MATLAB 中，如果将鼠标移动到 ans 结果上以突出显示，就可以看到空格。

```
>> blanks(4)
ans =
```

```
>> length(ans)
ans =
4
```

在连接字符串且希望中间插入若干空格时，使用此函数通常最有用。例如，这将在单词之间插入五个空格：

