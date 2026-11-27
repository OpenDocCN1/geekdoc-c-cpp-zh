# MATLAB 编程与问题求解实用入门指南 解答手册 第二版

## 第一部分：使用 MATLAB 进行编程入门

### 第 1 章：MATLAB 简介

#### 练习

- 1) 创建一个变量来存储硅的原子量（28.085）。

  ```
  >> siliconAtWt = 28.085
  siliconAtWt =
     28.0850
  ```

- 2) 创建一个变量 myage 并将你的年龄存储在其中。从变量的值中减一。向变量的值中加二。

  ```
  >> myage = 35;
  >> myage = myage - 1;
  >> myage = myage + 2;
  ```

- 3) 使用内置函数 namelengthmax 来查找在你的 MATLAB 版本中，标识符名称最多可以包含多少个字符。

  ```
  >> namelengthmax
  ans =
     63
  ```

- 4) 更详细地探索 format 命令。使用 help format 查找选项。尝试使用 format bank 来显示美元数值。

  ```
  >> format +
  >> 12.34
  ans =
  +
  >> -123
  ans =
  -
  >> format bank
  >> 33.4
  ans =
     33.40
  >> 52.435
  ans =
  ```

- 5) 找到一个格式选项，使其产生以下输出格式：

  ```
  >> 5/16 + 2/7
  ans =
    67/112
  ```

  ```
  >> format rat
  >> 5/16 + 2/7
  ans =
    67/112
  ```

- 6) 思考以下表达式的结果会是什么，然后输入它们来验证你的答案。

  - 25 / 4 * 4

    ```
    >> 25 / 4 * 4
    ans =
      25
    ```

  - 3 + 4 ^ 2

    ```
    >> 3 + 4 ^ 2
    ans =
      19
    ```

  - 4 \ 12 + 4

    ```
    >> 4 \ 12 + 4
    ans =
      7
    ```

  - 3 ^ 2

    ```
    >> 3 ^ 2
    ans =
      9
    ```

  - (5 - 2) * 3

    ```
    >> (5 - 2) * 3
    ans =
      9
    ```

- 7) 三个电阻 R1、R2 和 R3 并联的总电阻 RT 由以下公式给出

  ![](img/98c17dd5a9b7314ba97896070760bf9f_2_0.png)

  为三个电阻创建变量并为每个变量存储值，然后计算总电阻。

  ```
  >> r1 = 3;
  >> r2 = 2.2;
  >> r3 = 1.5;
  >> rt = 1/(1/r1 + 1/r2 + 1/r3)
  rt =
      0.6875
  ```

随着世界变得更加“扁平”，工程师和科学家能够与世界其他地区的同事合作变得越来越重要。将数据从一个单位系统正确转换到另一个单位系统（例如，从公制系统转换到美制系统，或反之）至关重要。

- 8) 创建一个变量 pounds 来存储以磅为单位的重量。将其转换为千克，并将结果赋值给变量 kilos。转换系数是 1 千克 = 2.2 磅。

  ```
  >> pounds = 30;
  >> kilos = pounds / 2.2
  kilos =
     13.6364
  ```

- 9) 创建一个变量 ftemp 来存储华氏温度（F）。将其转换为摄氏温度（C），并将结果存储在变量 ctemp 中。转换系数是 C = (F – 32) * 5/9。

  ```
  >> ftemp = 75;
  >> ctemp = (ftemp - 32) * 5/9
  ctemp =
     23.8889
  ```

- 10) 找到另一个可在单位系统之间转换的量。

  ```
  >> kmPerMile = 1.6093;
  >> miles = 6;
  >> km = miles * kmPerMile
  km =
     9.6558
  ```

- 11) 函数 sin 计算并返回弧度角的正弦值。使用 help elfun 查找返回角度正弦值的函数名称。验证调用该函数并传入 90 度的结果是否为 1。

  ```
  >> sind(90)
  ans =
       1
  ```

- 12) 向量可以由其直角坐标 x 和 y 表示，也可以由其极坐标 r 和 theta 表示。它们之间的关系由以下方程给出：
  x = r * cos(theta)
  y = r * sin(theta)

  将极坐标的值赋给变量 r 和 theta。然后，使用这些值，将相应的直角坐标赋给变量 x 和 y。

  ```
  >> r = 5;
  >> theta = 0.5;
  >> x = r * cos(theta)
  x =
      4.3879
  >> y = r * sin(theta)
  y =
      2.3971
  ```

- 13) 风常常会让空气感觉比实际温度更冷。风寒指数（WCF）衡量在给定空气温度 T（华氏度）和风速 V（英里/小时）下感觉有多冷。WCF 的一个公式是：
  WCF = 35.7 + 0.6 T – 35.7 (V^0.16) + 0.43 T (V^0.16)

  为温度 T 和风速 V 创建变量，然后使用此公式计算 WCF。

  ```
  >> t = 20;
  >> v = 11;
  >> wcf = 35.7 + 0.6*t - 35.7*v^0.16+0.43*t*v^0.16
  wcf =
      7.9267
  ```

- 14) 使用 help elfun 或进行实验来回答以下问题：

  - fix(3.5) 是否等同于 floor(3.5)？

    ```
    >> fix(3.5)
    ans =
        3
    >> floor(3.5)
    ans =
        3
    ```

  - fix(3.4) 是否等同于 fix(-3.4)？

    ```
    >> fix(3.4)
    ans =
        3
    >> fix(-3.4)
    ans =
        -3
    ```

  - fix(3.2) 是否等同于 floor(3.2)？

    ```
    >> fix(3.2)
    ans =
      3
    >> floor(3.2)
    ans =
      3
    ```

  - fix(-3.2) 是否等同于 floor(-3.2)？

    ```
    >> fix(-3.2)
    ans =
     -3
    >> floor(-3.2)
    ans =
     -4
    ```

  - fix(-3.2) 是否等同于 ceil(-3.2)？

    ```
    >> fix(-3.2)
    ans =
     -3
    >> ceil(-3.2)
    ans =
     -3
    ```

- 15) 为以下内容找到 MATLAB 表达式

  \(\sqrt{19}\)

  ```
  sqrt(19)
  ```

  \(3^{1.2}\)

  ```
  3^1.2
  ```

  \(\tan(\pi)\)

  ```
  tan(pi)
  ```

- 16) 使用 intmin 和 intmax 来确定可以存储在类型 uint32 和 uint64 中的值的范围。

  ```
  >> intmin('uint32')
  ans =
       0
  >> intmax('uint32')
  ans =
  4294967295
  >> intmin('uint64')
  ans =
       0
  >> intmax('uint64')
  ans =
  18446744073709551615
  ```

- 17) 对于实数类型是否有 intmin 和 intmax 的等价物？使用 help 来查找。

  ```
  >> realmin
  ans =
  2.2251e-308
  >> realmin('double')
  ans =
  2.2251e-308
  >> realmin('single')
  ans =
  1.1755e-38
  >> realmax
  ans =
  1.7977e+308
  ```

- 18) 将带有小数位的数字存储在 double 变量（默认类型）中。将该变量转换为 int32 类型，并将结果存储在新变量中。

  ```
  >> num = 13.45
  num =
  13.4500
  >> intnum = int32(num)
  intnum =
    13
  ```

- 19) 生成一个随机

  - 范围从 0 到 1 的实数

    ```
    rand
    ```

  - 范围从 0 到 20 的实数

    ```
    rand * 20
    ```

  - 范围从 20 到 50 的实数

    ```
    rand*(50-20)+20
    ```

  - 范围从 0 到 10 的整数

    ```
    round(rand * 10)
    ```

  - 范围从 0 到 11 的整数

    ```
    round(rand * 11)
    ```

  - 范围从 50 到 100 的整数

    ```
    round(rand*(100-50)+50)
    ```

- 20) 打开一个新的命令行窗口，输入 **rand** 以获取一个随机实数。记下该数字。然后，退出 MATLAB 并重复此操作，再次记下随机数；它应该与之前相同。最后，退出 MATLAB 并再次打开一个新的命令行窗口。这次，在生成随机数之前更改种子；它应该与之前不同。

  ```
  >> rand
  ans =
  0.8147

  >> rng('shuffle')
  >> rand
  ans =
  0.4808
  ```

- 21) 在 ASCII 字符编码中，字母按顺序排列：‘a’ 在 ‘b’ 之前，‘A’ 也在 ‘B’ 之前。然而，小写字母和大写字母哪个在前？

  ```
  >> int32('a')
  ans =
      97

  >> int32('A')
  ans =
      65
  ```

大写字母

- 22) 在字符编码中将字符串 'xyz' 上移 2 个字符。

  ```
  >> char('xyz' + 2)
  ans =
  z{|
  ```

- 23) 使用冒号运算符，创建以下行向量

  3   4   5   6
  1.0000   1.5000   2.0000   2.5000   3.0000
  5   4   3   2

  ```
  >> 3:6
  ans =
  3   4   5   6
  ```

  ```
  >> 1 : .5 : 3
  ans =
  1.0000   1.5000   2.0000   2.5000   3.0000
  ```

  ```
  >> 5 :-1 : 2
  ans =
  5   4   3   2
  ```

- 24) 使用 linspace 函数，创建以下行向量

  -3   -6   -9   -12   -15
  9   7   5

  ```
  >> linspace(4, 8, 3)
  ans =
  4   6   8
  ```

  ```
  >> linspace(-3, -15, 5)
  ans =
  -3   -6   -9   -12   -15
  ```

  ```
  >> linspace(9, 5, 3)
  ans =
  9   7   5
  ```

- 25) 使用 linspace 和冒号运算符分别两次创建以下行向量：

  1   2   3   4   5   6   7   8   9   10

  ```
  >> 1:10
  ans =
   1   2   3   4   5   6   7   8   9   10

  >> linspace(1,10,10)
  ans =
   1   2   3   4   5   6   7   8   9   10
  ```

  2   7   12

  ```
  >> 2:5:12
  ans =
   2   7   12

  >> linspace(2,12,3)
  ans =
   2   7   12
  ```

- 26) 创建一个变量 myend，其中存储范围从 8 到 12 的随机整数。使用冒号运算符，创建一个从 1 到 myend、步长为 3 的向量。

  ```
  >> myend = randi([8,12])
  myend =
      8

  >> vec = 1:3:myend
  vec =
   1   4   7
  ```

- 27) 使用冒号运算符和转置运算符，创建一个值从 -1 到 1、步长为 0.2 的列向量。

  ```
  >> rowVec = -1:0.2:1;
  >> rowVec'
  ans =
   -1.0000
   -0.8000
   -0.6000
   -0.4000
   -0.2000
    0
    0.2000
    0.4000
    0.6000
    0.8000
    1.0000
  ```





28) 编写一个表达式，该表达式仅引用向量中编号为奇数的元素，与向量的长度无关。在包含奇数个和偶数个元素的向量上测试你的表达式。

```
>> vec = 1:8;
>> vec(1:2:end)
ans =
     1     3     5     7

>> vec = 1:9;
>> vec(1:2:end)
ans =
     1     3     5     7     9
```

29) 创建一个向量变量 vec，其长度可以是任意值。然后，编写赋值语句，将向量的前半部分存储在一个变量中，将后半部分存储在另一个变量中。确保你的赋值语句是通用的，无论 vec 包含偶数个还是奇数个元素都能工作（提示：使用诸如 fix 之类的舍入函数）。

```
>> vec = 1:9;
>> half1 = vec(1:fix(length(vec)/2))
half1 =
     1     2     3     4

>> shalf = vec(fix(length(vec)/2)+1:end)
shalf =
     5     6     7     8     9
```

30) 生成一个 2 x 3 的随机矩阵，其中包含：

- 范围从 0 到 1 的实数

```
>> rand(2,3)
ans =
    0.0215    0.7369    0.7125
    0.7208    0.4168    0.1865
```

- 范围从 0 到 10 的实数

```
>> rand(2,3)*10
ans =
   8.0863    2.2456    8.3067
   2.9409    4.0221    5.0677
```

- 范围从 5 到 20 的整数

```
>> randi([5, 20], 2, 3)
ans =
   18   17   5
   11   11   7
```

31) 创建一个变量 rows，其值为 1 到 5 之间的随机整数。创建一个变量 cols，其值为 1 到 5 之间的随机整数。创建一个全零矩阵，其维度由 rows 和 cols 的值给定。

```
>> rows = randi([1,5])
rows =
 3
>> cols = randi([1,5])
cols =
 2
>> zeros(rows,cols)
ans =
 0   0
 0   0
 0   0
```

32) 找到一种高效的方法来生成以下矩阵：

mat =
 7   8   9   10
12  10   8   6

然后，针对矩阵 mat，给出能够完成以下操作的表达式：

- 引用第一行第三列的元素
- 引用整个第二行
- 引用前两列

```
>> mat = [7:10; 12: -2: 6]
mat =
 7   8   9   10
12  10   8   6
>> mat(1,3)
ans =
 9
>> mat(2,:)
ans =
 12  10   8   6
>> mat(:,1:2)
ans =
 7   8
 12  10
```

33) 创建一个 2 x 3 的矩阵变量 mymat。将此矩阵变量传递给以下每个函数，并确保你理解结果：fliplr、flipud 和 rot90。你可以以多少种不同的方式重塑它？

```
>> mat = randi([1,20], 2,3)
mat =
   16     5     8
   15    18     1
>> fliplr(mat)
ans =
    8     5    16
    1    18    15
>> flipud(mat)
ans =
   15    18     1
   16     5     8
>> rot90(mat)
ans =
    8     1
    5    18
   16    15
>> rot90(rot90(mat))
ans =
    1    18    15
    8     5    16
>> reshape(mat,3,2)
ans =
   16    18
   15     8
    5     1
>> reshape(mat,1,6)
ans =
   16   15     5    18     8     1
>> reshape(mat,6,1)
ans =
   16
   15
    5
   18
    8
    1
```

34) 创建一个全零的 4 x 2 矩阵并将其存储在变量中。然后，用包含 3 和 6 的向量替换矩阵中的第二行。

```
>> mymat = zeros(4,2)
mymat =
   0   0
   0   0
   0   0
   0   0
>> mymat(2,:) = [3 6]
mymat =
     0     0
     3     6
     0     0
     0     0
```

35) 创建一个向量 x，包含范围从 \(-\pi\) 到 \(+\pi\) 的 20 个等间距点。创建一个向量 y，其值为 sin(x)。

```
>> x = linspace(-pi,pi,20) ;
>> y = sin(x) ;
```

36) 创建一个 3 x 5 的随机整数矩阵，每个元素的范围从 -5 到 5。获取每个元素的符号。

```
>> mat = randi([-5,5], 3,5)
mat =
     5     4     1    -1    -5
     4     4    -1    -3     0
    -2     1     0     0     4
>> sign(mat)
ans =
     1     1     1    -1    -1
     1     1    -1    -1     0
     1    -1     1     0     1
```

37) 创建一个 4 x 6 的随机整数矩阵，每个元素的范围从 -5 到 5，并将其存储在变量中。创建另一个矩阵，存储原始矩阵中每个对应元素的绝对值。

```
>> mat = randi([-5,5], 4, 6)
mat =
    -3    -2    -2     3     4    -1
     1     3    -1     3     0    -2
    -5    -3    -1    -2    -2    -5
    -1     1     5     3    -2     4
>> posmat = abs(mat)
posmat =
     3     2     2     3     4     1
     1     3     1     3     0     2
     5     3     1     2     2     5
     1     1     5     3     2     4
```

38) 创建一个 3 x 5 的随机实数矩阵。删除第三行。

```
>> mat = rand(3,5)
mat =
    0.5226    0.9797    0.8757    0.0118    0.2987
    0.8801    0.2714    0.7373    0.8939    0.6614
    0.1730    0.2523    0.1365    0.1991    0.2844
>> mat(3,:) = []
mat =
    0.5226    0.9797    0.8757    0.0118    0.2987
    0.8801    0.2714    0.7373    0.8939    0.6614
```

39) 创建一个向量变量 vec。找出尽可能多的表达式来引用向量中的最后一个元素，而不假设你知道它有多少个元素（即，使你的表达式具有通用性）。

```
>> vec = 1:2:9
vec =
    1     3     5     7     9
>> vec(end)
ans =
     9
>> vec(numel(vec))
ans =
     9
>> vec(length(vec))
ans =
     9
>> v = fliplr(vec)
v =
     9     7     5     3     1
>> v(1)
ans =
     9
```

40) 创建一个矩阵变量 mat。找出尽可能多的表达式来引用矩阵中的最后一个元素，而不假设你知道它有多少个元素、行或列（即，使你的表达式具有通用性）。

```
>> mat = [12:15; 6:-1:3]
mat =
    12    13    14    15
     6     5     4     3
>> mat(end,end)
ans =
     3
>> mat(end)
ans =
     3
>> [r c] = size(mat);
>> mat(r,c)
ans =
     3
```

41) 创建一个三维矩阵并获取其大小。

```
>> mat3d = ones(3,5,2)
mat3d(:,:,1) =
 1     1     1     1     1
 1     1     1     1     1
 1     1     1     1     1
mat3d(:,:,2) =
 1     1     1     1     1
 1     1     1     1     1
 1     1     1     1     1
>> size(mat3d)
ans =
 3     5     2
```

42) 内置函数 clock 返回一个包含 6 个元素的向量：前三个是当前日期（年、月、日），最后三个表示当前时间（小时、分钟、秒）。秒是实数，但其他所有元素都是整数。将 clock 的结果存储在名为 myc 的变量中。然后，将该变量的前三个元素存储在变量 today 中，将最后三个元素存储在变量 now 中。对向量变量 now 使用 fix 函数，仅获取当前时间的整数部分。

```
>> myc = clock
myc =
  1.0e+03 *
  2.0110 0.0070 0.0100 0.0130 0.0520 0.0537
>> today = myc(1:3)
today =
   2011    7   10
>> now = myc(4:end)
now =
  13.0000  52.0000  53.6860
>> fix(now)
ans =
   13   52   53
```

### 第 2 章：MATLAB 编程入门

#### 练习

1) 编写一个简单的脚本来计算空心球的体积，

\(\frac{4\pi}{3}(r_o^3 - r_i^3)\)

其中 \(r_i\) 是内半径，\(r_o\) 是外半径。为内半径分配一个变量值，也为外半径分配另一个变量值。然后，使用这些变量，将体积分配给第三个变量。在脚本中包含注释。

```
Ch2Ex1.m
% This script calculates the volume of a hollow sphere
% Assign values for the inner and outer radii
ri = 5.1
ro = 6.8
% Calculate the volume
vol = (4*pi)/3*(ro^3-ri^3)
```

2) 原子量是一摩尔化学元素原子的重量。例如，氧的原子量为 15.9994，氢的原子量为 1.0079。编写一个脚本来计算过氧化氢的分子量，它由两个氢原子和两个氧原子组成。在脚本中包含注释。使用 **帮助** 查看脚本中的注释。

```
Ch2Ex2.m
% Calculates the molecular weight of hydrogen peroxide
% Initialize the atomic weights for oxygen and hydrogen
atWtOxygen = 15.9994;
atWtHydrogen = 1.0079;
% Hydrogen peroxide is 2 atoms of hydrogen and 2 of oxygen
molWtHydrogenPeroxide = 2*atWtHydrogen + 2 * atWtOxygen
```

>> help ch2ex2
计算过氧化氢的分子量

3) 编写一个 **输入** 语句，提示用户以字符串形式输入化学元素的名称。然后，查找字符串的长度。

```
>> elemname = input('Enter a chemical element: ', 's');
Enter a chemical element: hydrogen
>> length(elemname)
ans =
   8
```




- 4) 编写一个 **输入** 语句，提示用户输入一个实数，并将其存储在变量中。然后，使用 **fprintf** 函数以 2 位小数打印该变量的值。

```
>> realnum = input('Enter a real number: ');
Enter a real number: 45.789
>> fprintf('The number is %.2f\n', realnum)
The number is 45.79
```

- 5) **输入** 函数可用于输入向量，例如：

```
>> vec = input('Enter a vector: ')
Enter a vector: 4:7
vec =
 4   5   6   7
```

尝试此操作，并找出用户如何输入矩阵。

```
>> mat = input('Enter a matrix: ')
Enter a matrix: [4:6; 9:11]

mat =
 4   5   6
 9  10  11

>> mat = input('Enter a matrix: ')
Enter a matrix: zeros(2)

mat =
 0   0
 0   0
```

- 6) 在命令窗口中尝试使用 **fprintf** 函数处理实数。记录每种情况下发生的情况。使用 **fprintf** 打印实数 12345.6789。

```
realnum = 12345.6789;
```

- 不指定任何字段宽度

```
>> fprintf('The number is %f\n', realnum)
The number is 12345.678900
```

- 字段宽度为 10，保留 4 位小数

```
>> fprintf('The number is %10.4f\n', realnum)
The number is 12345.6789
```

- 字段宽度为 10，保留 2 位小数

```
>> fprintf('The number is %10.2f\n', realnum)
The number is   12345.68
```

- 字段宽度为 6，保留 4 位小数

```
>> fprintf('The number is %6.4f\n', realnum)
The number is 12345.6789
```

- 字段宽度为 2，保留 4 位小数

```
>> fprintf('The number is %2.4f\n', realnum)
The number is 12345.6789
```

- 7) 在命令窗口中尝试使用 fprintf 函数处理整数。记录每种情况下发生的情况。使用 fprintf 打印整数 12345。

```
intnum = 12345;
```

- 不指定任何字段宽度

```
>> fprintf('The number is %d\n', intnum)
The number is 12345
```

- 字段宽度为 5

```
>> fprintf('The number is %5d\n', intnum)
The number is 12345
```

- 字段宽度为 8

```
>> fprintf('The number is %8d\n', intnum)
The number is   12345
```

- 字段宽度为 3

```
>> fprintf('The number is %3d\n', intnum)
The number is 12345
```

- 8) 创建以下变量
x = 12.34;
y = 4.56;
然后，使用这些变量填写 fprintf 语句，以完成以下操作：

```
>> fprintf('x is %8.3f\n', x)
x is 12.340
>> fprintf('x is %.f\n', x)
x is 12
>> fprintf('y is %.1f\n', y)
y is 4.6
>> fprintf('y is %-8.1f!\n', y)
y is 4.6 !
```

- 9) 编写一个脚本，提示用户输入矩形的长和宽，并以 2 位小数打印其面积。在脚本中添加注释。

##### Ch2Ex9.m

```
% Calculate the area of a rectangle
% Prompt the user for the length and width
length = input('Enter the length of the rectangle: ');
width = input('Enter the width of the rectangle: ');
% Calculate and print the area
rect_area = length * width;
fprintf('The area of the rectangle is %.2f\n', rect_area)
```

- 10) 编写一个名为 echoname 的脚本，提示用户输入姓名，然后以以下格式在句子中回显打印姓名（使用 %s 打印）：

```
>> echoname
What is your name? Susan
Wow, your name is Susan!
```

##### echoname.m

```
% Prompt the user and echo print name
iname = input('What is your name? ','s');
fprintf('Wow, your name is %s!\n',iname)
```

- 11) 编写一个名为 echostring 的脚本，提示用户输入字符串，并将字符串加引号回显打印：

```
>> echostring
Enter your string: hi there
Your string was: 'hi there'
```

##### echostring.m

```
% Prompt the user and print a string in quotes
str = input('Enter your string: ', 's');
fprintf('Your string was: ''%s''\n',str)
```

- 12) 在公制系统中，流体流量以立方米每秒（m³/s）为单位进行测量。每秒立方英尺（ft³/s）相当于 0.028 m³/s。编写一个名为 flowrate 的脚本，提示用户输入立方米每秒的流量，并打印相当于立方英尺每秒的流量。以下是运行脚本的示例。您的脚本必须产生与此完全相同格式的输出：

```
>> flowrate
Enter the flow in m^3/s: 15.2
A flow rate of 15.200 meters per sec
is equivalent to 542.857 feet per sec
```

##### flowrate.m

```
% Converts a flow rate from cubic meters per second
% to cubic feet per second

cubMperSec = input('Enter the flow in m^3/s : ');
cubFperSec = cubMperSec / .028;
fprintf('A flow rate of %.3f meters per sec\n', ...
    cubMperSec)
fprintf('Is equivalent to %.3f feet per sec\n', ...
    cubFperSec)
```

- 13) 平均而言，某地区的人们将 8% 到 10% 的收入用于食品。编写一个脚本，提示用户输入年收入。然后打印通常每年用于食品的范围。同时，打印每月范围。

##### Ch2Ex13.m

```
% Calculates and prints the likely $ amount spent on food
% based on annual income

income = input('Enter your annual income: ');
fprintf('You are likely to spend between $%.2f\n',.08*income)
fprintf('and $%.2f annually on food.\n\n', .1*income)

% print the monthly range
fprintf('You are likely to spend between $%.2f\n', .08*income/12)
fprintf('and $%.2f monthly on food.\n', .1*income/12)
```

- 14) 机翼载荷（即飞机重量除以机翼面积）是航空工程中的一个重要设计因素。编写一个脚本，提示用户输入飞机重量（千克）和机翼面积（平方米），并计算并打印飞机的机翼载荷（千克/平方米）。

##### Ch2Ex14.m

```
% Calculates the wing loading for an airplane
% Prompt the user for the weight and wing area of the plane
plane_weight = input('Enter the weight of the airplane: ');
wing_area = input('Enter the wing area: ');

% Calculate and print the wing loading
fprintf('The wing loading is %.2f\n', plane_weight/wing_area)
```

- 15) 编写一个脚本，为点的 x 坐标和 y 坐标赋值，然后使用绿色 + 绘制该点。

##### Ch2Ex15.m

```
% Prompt the user for the coordinates of a point and plot
% the point using a green +
x = input('Enter the x coordinate: ');
y = input('Enter the y coordinate: ');
plot(x,y, 'g+')
```

- 16) 绘制 x 从 -2 到 2（步长为 0.1）的 exp(x)。在图上添加适当的标题，并标记坐标轴。

##### Ch2Ex16.m

```
% Plots exp(x)
x = -2:0.1:2;
y = exp(x);
plot(x,y,'*')
title('Exp(x)')
xlabel('x')
ylabel('exp(x)')
```

- 17) 创建一个向量 x，其值从 1 到 100，步长为 5。创建一个向量 y，它是 x 中每个值的平方根。绘制这些点。现在，使用 bar 函数而不是 plot 来获取柱状图。

##### Ch2Ex17.m

```
% Plots same x and y points using bar and plot
clf
x = 1:5:100;
y = sqrt(x);
plot(x,y,'*')
title('sqrt(x)')
figure(2)
bar(x,y)
title('sqrt(x)')
```

- 18) 创建一个存储 1 到 100 范围内随机整数的 y 向量。创建一个从 1 迭代到 y 向量长度的 x 向量。使用不同的颜色、线型和图形符号尝试 plot 函数。

##### Ch2Ex18.m

```
% Experiment with plot symbols and line types
y = randi([1, 100],1,15)
x = 1:length(y);
clf
plot (x,y,'rv')
figure(2)
plot (x,y,'g*:')
```

- 19) 绘制 x 从 0 到 pi 的 sin(x)（在单独的图形窗口中）：

- 使用此范围内的 10 个点
- 使用此范围内的 100 个点

##### Ch2Ex19.m

```
% Plots sin(x) with 10 points and 100 points in range 0 to pi
x = linspace(0,pi,10);
y = sin(x);
clf
figure(1)
plot (x,y,'k*')
title('sin(x) with 10 points')
figure(2)
x = linspace(0,pi);
y = sin(x);
plot (x,y,'k*')
title('sin(x) with 100 points')
```

- 20) 温度、空气密度和气压等大气特性在航空中很重要。创建一个文件，存储不同高度下的开尔文温度。高度在第一列，温度在第二列。例如，它可能如下所示：

| 高度 | 温度 |
|------|------|
| 1000 | 288 |
| 2000 | 281 |
| 3000 | 269 |
| 5000 | 256 |
| 10000 | 223 |




编写一个脚本，将这些数据加载到矩阵中，将其分离为向量，然后使用适当的轴标签和标题绘制数据。

```
Ch2Ex20.m
% Read altitudes and temperatures from a file and plot
load alttemps.dat
altitudes = alttemps(:,1);
temps = alttemps(:,2);
plot(altitudes, temps, 'k*')
xlabel('Altitudes')
ylabel('Temperatures')
title('Atmospheric Data')
```

##### 21) 创建一个 3×6 的随机整数矩阵，每个元素的范围为 50 到 100。将其写入名为 randfile.dat 的文件。然后，创建一个新的随机整数矩阵，这次将其设为 2×6 的随机整数矩阵，每个元素的范围为 50 到 100。将此矩阵追加到原始文件中。然后，读取该文件（将读取到名为 randfile 的变量中），以确保操作成功！

```
>> mat = randi([50,100], 3,6)
mat =
 91   96   64   99   98   57
 96   82   77   58   74   71
 56   54   98   99   90   96
>> save randfile.dat mat -ascii
>> newmat = randi([50,100], 2,6)
newmat =
 90   83   93   84   87   83
 98   51   97   88   70   58
>> save randfile.dat newmat -ascii -append
>> load randfile.dat
>> randfile
randfile =
 91   96   64   99   98   57
 96   82   77   58   74   71
 56   54   98   99   90   96
 90   83   93   84   87   83
 98   51   97   88   70   58
```

##### 22) 创建一个名为 "testtan.dat" 的文件，包含两行，每行三个实数（有些为负，有些为正，范围在 -1 到 3 之间）。该文件可以在编辑器中创建，或从矩阵保存。然后，将文件加载到矩阵中，并计算结果矩阵中每个元素的正切值。

```
>> mat = rand(2,3)*4-1
```

```
mat =
    1.8242    0.1077   -0.6115
   -0.8727   -0.8153    2.2938
>> save testtan.dat mat -ascii
>> load testtan.dat
>> tan(testtan)
ans =
   -3.8617    0.1081   -0.7011
   -1.1918   -1.0617   -1.1332
```

##### 23) 编写一个名为 calcrectarea 的函数，用于计算并返回矩形的面积。将长度和宽度作为输入参数传递给该函数。

```
calcrectarea.m
function area = calcrectarea(length, width)
% This function calculates the area of a rectangle
% Format of call: calcrectarea(length, width)
% Returns the area

area = length * width;
end
```

##### 24) 编写一个名为 fn 的函数，用于计算 y 作为 x 的函数，如下所示：

$y = x^3 - 4x^2 + \sin(x)$

以下是使用该函数的两个示例：

```
>> help fn
   Calculates y as a function of x

>> y = fn(7)
y =
   147.6570
```

```
fn.m
function out = fn(x)
% Calculates y as a function of x

% Format of call: fn(x)
% Returns x^3-4*x^2+sin(x)

out = x^3 - 4*x^2 + sin(x);
end
```

诸如生物质能等可再生能源正受到越来越多的关注。生物质能单位包括兆瓦时（MWh）和吉焦（GJ）。1 MWh 等于 3.6 GJ。例如，1 立方米木屑可产生 1 MWh。

##### 25) 编写一个名为 mwh_to_gj 的函数，用于将 MWh 转换为 GJ。以下是使用该函数的一些示例。

```
>> mwh = 3.3;
>> gj = mwh_to_gj(mwh)
gj =
   11.8800

>> disp(mwh_to_gj(1.1))
   3.9600

>> help mwh_to_gj
   Converts from MWh to GJ
```

```
mwh_to_gj.m
function out = mwh_to_gj(mwh)
% Converts from MWh to GJ
% Format of call: mwh_to_gj(mwh)
% Returns gigajoules
out = mwh * 3.6;
end
```

##### 26) 飞机的速度通常以英里/小时或米/秒给出。编写一个函数，接收一个输入参数（以英里/小时为单位的飞机速度），并返回以米/秒为单位的速度。相关换算系数为：1 小时 = 3600 秒，1 英里 = 5280 英尺，1 英尺 = 0.3048 米。

```
convertVel.m
function velmps = convertVel(velmph)
% Convert the velocity of an aircraft from
% miles per hour to meters per second
% Format of call: convertVel(mph)
% Returns velocity in mps
velmps = velmph/3600*5280*.3048;
end
```

##### 27) 如果将一定金额（称为本金 P）存入银行账户，年利率为 i 且按年复利，则 n 年后账户中的总金额 Tn 由以下公式给出：

$T_n = P (1 + i)^n$

编写一个函数，接收 P、i 和 n 作为输入参数，并返回总金额 Tn。同时，给出调用该函数的示例。

```
function totMoney = account(p,i,n)
% Calculates the amount of money in an account
% after n years at interest rate i with a
% principal p invested
% Format of call: account(p,i,n)
% Returns total of money after n years

totMoney = p * (1+i)^n;
end
```

>> format bank
>> total = account(50000, 0.05, 10)
total =
   81444.73

##### 28) 列出脚本与函数之间的一些区别。

- 函数有头部，而脚本没有。
- 函数通常在文件末尾有 end。
- 函数被调用，而脚本被执行。
- 参数传递给函数，但不传递给脚本。
- 函数可以返回参数，而脚本不能。
- 块注释通常位于脚本的开头，但位于函数头部下方。

##### 29) 移动流体的速度可以通过总压和静压（Pt 和 Ps）之差来求得。对于水，其公式为

$V = 1.016 \sqrt{P_t - P_s}$

编写一个函数，接收总压和静压作为输入参数，并返回水的速度。

##### fluidvel.m

```
function waterVel = fluidvel(totp, statp)
% Calculates the velocity of water given the
% total and static pressures
% Format: fluidvel(total pressure, static pressure)
% Returns the velocity of the water

waterVel = 1.016 * sqrt(totp-statp);
```

##### 30) 为一个项目，一些生物医学工程专业的学生正在设计一种设备，用于监测人在跑步机上的心率。当达到目标心率时，设备会通知受试者。对于中等活跃人群，目标心率（THR）的简单计算公式为 THR = (220 - A) * 0.6，其中 A 为该人的年龄。编写一个函数，计算并返回 THR。

```
findthr.m
function thr = findthr(age)
% Calculate the target heart rate for
% a person of a given age
% Format of call: findthr(age)
% Returns target heart rate

thr = (220 - age) * 0.6;
end
```

##### 31) 可以使用斯特林公式来近似计算阶乘：
$n! \approx \sqrt{2\pi n} * (n/e)^n$
编写一个函数来实现此功能，将 n 的值作为参数传递。

```
stirling.m
function approxNFact = stirling(n)
% Approximate n! using Stirling's formula
% Format of call: stirling(n)
% Returns approximate factorial of n

approxNFact = sqrt(2*pi*n) * (n/exp(1))^n;
end
```

##### 32) 工厂生产 n 个单位（n 为整数）特定产品的成本由以下方程给出：
$C(n) = 5n^2 - 44n + 11$
编写一个名为 mfgcost 的脚本，该脚本将

- 提示用户输入单位数量 n
- 调用一个名为 costn 的函数，该函数计算并返回生产 n 个单位的成本
- 打印结果（格式必须与下面所示完全一致）

接下来，编写函数 costn，该函数仅接收 n 作为输入参数，并计算并返回生产 n 个单位的成本。以下是执行脚本的示例：

```
>> mfgcost
Enter the number of units: 100
The cost for 100 units will be $45611.00
>>
```

##### mfgcost.m

```
% Prompts the user for the number of units, calls a function
% to calculate the cost for producing that many units, and
% prints this result
n = input('Enter the number of units: ');
costPerN = costn(n);
fprintf('The cost for %d units will be ',n)
fprintf('$%.2f\n', costPerN)
```

##### costn.m

```
function out = costn(n)
% Calculates the cost of manufacturing n
% units of a product
% Format of call: costn(n)
% Returns cost as 5*n^2-44*n+11
out = 5*n^2 - 44*n + 11;
end
```

##### 33) 换算取决于温度和其他因素，但近似认为 1 英寸的雨量相当于 6.5 英寸的雪量。编写一个脚本，提示用户输入英寸雨量，调用一个函数返回等效的雪量，并打印结果。同时编写该函数！

##### Ch2Ex33.m

```
% Prompt the user for a number of inches of rain
% and call a function to calculate the
% equivalent amount of snow
rain = input('How much rain in inches: ');
snow = rainToSnow(rain);
fprintf('% .1f inches of rain would be ', rain)
fprintf('%.1f inches of snow\n', snow)
```

##### rainToSnow.m

```
function outsnow = rainToSnow(rain)
% Calculate equivalent amount of snow
% given rainfall in inches
% Format of call: rainToSnow(rain)
```



% Returns equivalent snowfall
outsnow = rain * 6.5;
end

##### 34) 正四面体的体积 V 由 V = 1/12 √2 s³ 给出，其中 s 是构成四面体面的等边三角形的边长。编写一个程序来计算该体积。该程序将由一个脚本和一个函数组成。函数将接收一个输入参数，即边长，并返回四面体的体积。脚本将提示用户输入边长，调用函数计算体积，并以漂亮的句子格式打印结果。为简单起见，我们将忽略单位。

```
Ch2Ex34.m
% Calculates and prints the volume of a regular tetrahedron
% Prompts user for length of sides, calls a function to
% calculate the volume, and prints the result
len = input('Enter the length of the sides: ');
volume = tetVol(len);
fprintf('The volume of a regular tetrahedron with ')
fprintf(' sides of length %.1f is %.2f\n', len, volume)
```

```
tetVol.m
function vol = tetVol(len)
% Calculates the volume of a regular tetrahedron
% Format of call: tetVol(side length)
% Returns volume
vol = 1/12 * sqrt(2) * len^3;
end
```

##### 35) 编写一个名为 pickone 的函数，它将接收一个输入参数 x（一个向量），并从向量中返回一个随机元素。例如，
>> pickone(4:7)
ans =
5
>> disp(pickone(-2:0))
-1
>> help pickone
pickone(x) returns a random element from vector x

```
pickone.m
function elem = pickone(invec)
% pickone(x) returns a random element from vector x
% Format of call: pickone(vector)
% Returns random element from the vector

len = length(invec);
ran = randi([1, len]);
elem = invec(ran);
end
```

##### 36) 函数可以返回向量作为结果。编写一个函数 `vecout`，它将接收一个整数参数，并返回一个向量，该向量从输入参数的值递增到其值加 5，使用冒号运算符。例如，
>> `vecout(4)`
ans =
4 5 6 7 8 9

```
vecout.m
function outvec = vecout(innum)
% Create a vector from innum to innum + 5
% Format of call: vecout(input number)
% Returns a vector input num : input num+5

outvec = innum:innum+5;
end
```

##### 37) 如果已知三角形两边的长度及其夹角，则可以计算第三边的长度。给定三角形两边（b 和 c）的长度以及它们之间的角度 α（以度为单位），第三边 a 的计算方法如下：
\(a^2 = b^2 + c^2 - 2bc \cos(\alpha)\)
编写一个脚本 `thirdside`，它将提示用户并读取 b、c 和 α（以度为单位）的值，然后计算并以 3 位小数打印 a 的值。（注意：要将角度从度转换为弧度，将角度乘以 \(\pi/180\)）。脚本的输出格式应完全如下：
>> `thirdside`
Enter the first side: 2.2
Enter the second side: 4.4
Enter the angle between them: 50
The third side is 3.429

For more practice, write a function to calculate the third side, so the script will call this function.

```
thirdside.m
% Calculates the third side of a triangle, given
% the lengths of two sides and the angle between them
b = input('Enter the first side: ');
c = input('Enter the second side: ');
alpha = input('Enter the angle between them: ');
alpha = alpha * pi / 180;
a = sqrt(b^2 + c^2 -2*b*c*cos(alpha));
fprintf('\nThe third side is %.3f\n', a)
```

##### 38) 一个零件正在车床上车削。零件的直径应为 20,000 mm。每 10 分钟测量一次直径，结果存储在名为 partdiam.dat 的文件中。创建一个数据文件来模拟此过程。文件将存储每个时间点的时间（分钟）和直径。绘制该数据。

| 0 | 25233 |
|---|---|
| 10 | 23432 |
| 20 | 21085 |
| 30 | 20374 |
| 40 | 20002 |

```
Ch2Ex38.m
% Read from a data file the diameter of a part every 10 minutes
% as it is turned on a lathe and plot this data
load partdiam.dat
mins = partdiam(:,1);
diams = partdiam(:,2);
plot(mins,diams,'k*')
xlabel('Minutes')
ylabel('part diameter')
```

##### 39) 为实验创建了一个名为“floatnums.dat”的文件。但是，它包含浮点（实）数，而需要的是整数。此外，文件不完全是正确的格式；值是按列存储而不是按行存储。例如，如果文件包含以下内容：

| 90.5792 | 27.8498 | 97.0593 |
|---|---|---|
| 12.6987 | 54.6882 | 95.7167 |
| 91.3376 | 95.7507 | 48.5376 |
| 63.2359 | 96.4889 | 80.0280 |
| 9.7540 | 15.7613 | 14.1886 |

真正需要的是：

| 91 | 13 | 91 | 63 | 10 |
|---|---|---|---|---|
| 28 | 55 | 96 | 96 | 16 |
| 97 | 96 | 49 | 80 | 14 |

按指定格式创建数据文件。编写一个脚本，从文件 floatnums.dat 读取数据到矩阵中，将数字四舍五入，并以所需格式将矩阵写入名为 intnums.dat 的新文件。

```
Ch2Ex39.m
% Reads in float numbers stored column-wise from a file,
% rounds them to integers and writes row-wise to a new file
load floatnums.dat
inums = round(floatnums)';
save intnums.dat inums -ascii
```

##### 40) 一个名为 costssales.dat 的文件存储了某公司过去 n 个季度（n 事先未定义）的一些成本和销售数据。成本在第一列，销售在第二列。例如，如果表示了五个季度，文件中将有五行，可能如下所示：

| 1100 | 800 |
|---|---|
| 1233 | 650 |
| 1111 | 1001 |
| 1222 | 1300 |
| 999 | 1221 |

编写一个名为 salescosts 的脚本，将数据从该文件读取到矩阵中。执行脚本时，它将执行三件事。首先，它将打印文件中表示了多少个季度，例如：

```
>> salescosts
There were 5 quarters in the file
```

接下来，它将在带有图例（使用默认坐标轴）的 Figure 窗口中使用黑色圆圈绘制成本，使用黑色星号（*）绘制销售，如图 2.8 所示。

##### 图 2.8 成本和销售数据图

![](img/98c17dd5a9b7314ba97896070760bf9f_33_0.png)

最后，脚本将以不同的顺序将数据写入名为 *newfile.dat* 的新文件。销售将是第一行，成本将是第二行。例如，如果文件如上所示，则生成的文件将存储以下内容：

| 800 | 650 | 1001 | 1300 | 1221 |
| --- | --- | --- | --- | --- |
| 1100 | 1233 | 1111 | 1222 | 999 |

不应假设文件中的行数已知。

```
salescosts.m

load costssales.dat

costs = costssales(:,1);
sales = costssales(:,2);

len = length(costs); % or sales

x = 1:len; % Note: not necessary
plot(x,costs,'ko')
hold on
plot(x,sales,'k*')
legend('Costs', 'Sales')
fprintf('There were %d quarters in the file\n', len)
neworder = rot90(costssales)
% neworder = flipud(costssales');
save newfile.dat neworder -ascii
```

