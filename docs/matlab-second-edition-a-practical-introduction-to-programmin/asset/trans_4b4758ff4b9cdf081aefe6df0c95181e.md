

V = \frac{1}{3} \pi r^2 h

其中 $r$ 是圆形底面的半径，$h$ 是圆锥的高。因此，计算圆锥体积的函数需要半径和高两个参数：

```
conevol.m
function outarg = conevol( radius, height)
% conevol calculates the volume of a cone
% Format of call: conevol( radius, height)
% Returns the volume
outarg = (pi/3) * radius ^ 2 * height;
end
```

由于函数头中有两个输入参数，调用函数时必须传递两个值。顺序很重要。传递给函数的第一个值存储在第一个输入参数中（在此例中为 radius），函数调用中的第二个参数传递给函数头中的第二个输入参数。

这一点非常重要：函数调用中的参数必须与函数头中的输入参数一一对应。以下是调用此函数的示例。函数返回的结果简单地存储在默认变量 ans 中。

```
>> conevol(4,6.1)
ans =
   102.2065
```

在下一个示例中，结果以两位小数的格式打印。

```
>> fprintf('The cone volume is %.2f\n',conevol(3, 5.5))
The cone volume is 51.84
```

## 练习 2.9

编写一个脚本，提示用户输入半径和高，调用函数 conevol 计算圆锥体积，并以简洁的句子格式打印结果。因此，该程序将由一个脚本和它调用的 conevol 函数组成。

## 练习 2.10

对于一个项目，我们需要一些材料来形成一个矩形。编写一个函数 calcrectarea，它将以英寸为单位接收矩形的长和宽作为输入参数，并返回矩形的面积。例如，该函数可以如下调用，其中结果存储在一个变量中，然后打印所需材料的量，向上取整到最近的平方英寸。

```
>> ra = calcrectarea(3.1, 4.4)
ra =
13.6400
>> fprintf('need %d sq in', ...
ceil(ra))
need 14 sq in
```

### 2.7.5 带有局部变量的函数

迄今讨论的函数都非常简单。然而，在许多情况下，函数中的计算更为复杂，可能需要在函数内部使用额外的变量；这些变量称为局部变量。

例如，正在用某种材料构建一个封闭圆柱，该材料每平方英尺的成本为一定金额。我们将编写一个函数，计算并返回给定半径和给定高度的圆柱的材料成本，向上取整到最近的平方英尺。封闭圆柱的总表面积为

SA = 2 * pi * r * h + 2 * pi * r^2

对于半径为 32 英寸、高度为 73 英寸、材料每平方英尺成本为 4.50 美元的圆柱，计算将由以下算法给出：

- 计算表面积 SA = 2 * pi * 32 * 73 + 2 * pi * 32 * 32 平方英寸。
- 将 SA 从平方英寸转换为平方英尺 = SA/144。
- 计算总成本 = 平方英尺的 SA * 每平方英尺成本。

该函数包含局部变量来存储中间结果。

```
cylcost.m
function outcost = cylcost(radius, height, cost)
% cylcost calculates the cost of constructing a closed
% cylinder
% Format of call: cylcost (radius, height, cost)
% Returns the total cost
% The radius and height are in inches
% The cost is per square foot
% Calculate surface area in square inches
surf_area = 2 * pi * radius * height + 2 * pi * radius ^ 2;
% Convert surface area in square feet and round up
surf_areasf = ceil(surf_area/144);
% Calculate cost
outcost = surf_areasf * cost;
end
```

以下显示调用该函数的示例：

```
>> cylcost(32,73,4.50)
ans =
  661.5000
>> fprintf('The cost would be $%.2f\n', cylcost(32,73,4.50))
The cost would be $661.50
```

## 总结

### 常见陷阱

- 在脚本或函数的不同位置以不同方式拼写变量名。
- 当需要字符输入时，忘记向 input 函数添加第二个 's' 参数。
- 打印时未使用正确的转换字符。
- 混淆 fprintf 和 disp。请记住，只有 fprintf 可以格式化。

### 编程风格指南

特别是对于较长的脚本和函数，首先编写算法。

- 使用注释来记录脚本和函数，如下所示：
  - 脚本顶部的一块连续注释，用于描述脚本
  - 函数头下方的一块连续注释，用于函数
  - 任何 M 文件（脚本或函数）中的注释，用于描述每个部分
- 确保 "H1" 注释行包含有用信息。
- 对于块注释，使用您组织的标准风格指南。
- 使用助记符标识符名称（有意义的名称，例如 radius 而不是 xyz）作为变量名和文件名。
- 使所有输出都易于阅读且信息丰富。
- 在 fprintf 打印的每个字符串末尾放置一个换行符，以便下一个输出或提示出现在下一行。
- 在所有图表的 x 和 y 轴上放置信息标签，并添加标题。
- 保持函数简短——通常不超过一页长。
- 抑制函数中所有赋值语句的输出。
- 返回值的函数通常不打印该值；它应简单地由函数返回。

| MATLAB 保留字 |
|-----------------------|
| function | end |

| MATLAB 函数和命令 |
|-------------------------------|
| type | ylabel | legend |
| input | title | grid |
| disp | axis | bar |
| fprintf | clf | load |
| plot | figure | save |
| xlabel | hold | |

| MATLAB 运算符 |
|-----------------|
| comment % |

## 练习

- 1. 编写一个简单的脚本，计算中空球体的体积，

  \(\frac{4\pi}{3}(r_o^3 - r_i^3)\)

  其中 \(r_i\) 是内半径，\(r_o\) 是外半径。为内半径分配一个变量值，也为外半径分配另一个变量值。然后，使用这些变量，将体积分配给第三个变量。在脚本中包含注释。

- 2. 原子量是一摩尔化学元素原子的重量。例如，氧的原子量为 15.9994，氢的原子量为 1.0079。编写一个脚本，计算过氧化氢的分子量，它由两个氢原子和两个氧原子组成。在脚本中包含注释。使用 help 查看脚本中的注释。

- 3. 编写一个输入语句，提示用户以字符串形式输入化学元素的名称。然后，查找字符串的长度。

- 4. 编写一个输入语句，提示用户输入一个实数，并将其存储在变量中。然后，使用 fprintf 函数以两位小数打印该变量的值。

- 5. input 函数可用于输入向量，例如：

  ```
  >> vec = input('Enter a vector: ')
  Enter a vector: 4:7
  vec =
   4  5  6  7
  ```

  尝试此操作，并确定用户如何输入矩阵。

- 6. 在命令窗口中尝试使用 **fprintf** 函数处理实数。记录每种情况发生什么。使用 **fprintf** 打印实数 12345.6789
  - 不指定任何字段宽度
  - 在字段宽度为 10 且带有四位小数的情况下
  - 在字段宽度为 10 且带有两位小数的情况下
  - 在字段宽度为 6 且带有四位小数的情况下
  - 在字段宽度为 2 且带有四位小数的情况下

- 7. 在命令窗口中尝试使用 **fprintf** 函数处理整数。记录每种情况发生什么。使用 **fprintf** 打印整数 12345
  - 不指定任何字段宽度
  - 在字段宽度为 5 的情况下
  - 在字段宽度为 8 的情况下
  - 在字段宽度为 3 的情况下

- 8. 创建以下变量：

  ```
  x = 12.34;
  y = 4.56;
  ```

  然后，使用这些变量填写 **fprintf** 语句，以完成以下操作：

  ```
  >> fprintf(
  x is 12.340
  >> fprintf(
  x is 12
  >> fprintf(
  y is 4.6
  >> fprintf(
  y is 4.6 !
  ```

- 9. 编写一个脚本，提示用户输入矩形的长和宽，并以两位小数打印其面积。在脚本中添加注释。

- 10. 编写一个名为 echoname 的脚本，提示用户输入姓名，然后以以下格式在句子中回显姓名（使用 %s 打印）：

  ```
  >> echoname
  What is your name? Susan
  Wow, your name is Susan!
  ```

- 11. 编写一个名为 echostring 的脚本，提示用户输入字符串，并将字符串加引号回显打印：

  ```
  >> echostring
  Enter your string: hi there
  Your string was: 'hi there'
  ```

- 12. 在公制系统中，流体流量以立方米每秒（m^3/s）为单位。每秒一立方英尺（ft^3/s）相当于 0.028 立方米每秒。编写一个名为 flowrate 的脚本，提示用户输入立方米每秒的流量，并将

