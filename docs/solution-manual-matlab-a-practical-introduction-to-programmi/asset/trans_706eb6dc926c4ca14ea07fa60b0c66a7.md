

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

### 21) 创建一个 3×6 的随机整数矩阵，每个元素的范围为 50 到 100。将其写入名为 randfile.dat 的文件。然后，创建一个新的随机整数矩阵，这次将其设为 2×6 的随机整数矩阵，每个元素的范围为 50 到 100。将此矩阵追加到原始文件中。然后，读取该文件（将读取到名为 randfile 的变量中），以确保操作成功！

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

### 22) 创建一个名为 "testtan.dat" 的文件，包含两行，每行三个实数（有些为负，有些为正，范围在 -1 到 3 之间）。该文件可以在编辑器中创建，或从矩阵保存。然后，将文件加载到矩阵中，并计算结果矩阵中每个元素的正切值。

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

### 23) 编写一个名为 calcrectarea 的函数，用于计算并返回矩形的面积。将长度和宽度作为输入参数传递给该函数。

```
calcrectarea.m
function area = calcrectarea(length, width)
% This function calculates the area of a rectangle
% Format of call: calcrectarea(length, width)
% Returns the area

area = length * width;
end
```

### 24) 编写一个名为 fn 的函数，用于计算 y 作为 x 的函数，如下所示：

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

### 25) 编写一个名为 mwh_to_gj 的函数，用于将 MWh 转换为 GJ。以下是使用该函数的一些示例。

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

### 26) 飞机的速度通常以英里/小时或米/秒给出。编写一个函数，接收一个输入参数（以英里/小时为单位的飞机速度），并返回以米/秒为单位的速度。相关换算系数为：1 小时 = 3600 秒，1 英里 = 5280 英尺，1 英尺 = 0.3048 米。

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

### 27) 如果将一定金额（称为本金 P）存入银行账户，年利率为 i 且按年复利，则 n 年后账户中的总金额 Tn 由以下公式给出：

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

### 28) 列出脚本与函数之间的一些区别。

- 函数有头部，而脚本没有。
- 函数通常在文件末尾有 end。
- 函数被调用，而脚本被执行。
- 参数传递给函数，但不传递给脚本。
- 函数可以返回参数，而脚本不能。
- 块注释通常位于脚本的开头，但位于函数头部下方。

### 29) 移动流体的速度可以通过总压和静压（Pt 和 Ps）之差来求得。对于水，其公式为

$V = 1.016 \sqrt{P_t - P_s}$

编写一个函数，接收总压和静压作为输入参数，并返回水的速度。

### fluidvel.m

```
function waterVel = fluidvel(totp, statp)
% Calculates the velocity of water given the
% total and static pressures
% Format: fluidvel(total pressure, static pressure)
% Returns the velocity of the water

waterVel = 1.016 * sqrt(totp-statp);
```

### 30) 为一个项目，一些生物医学工程专业的学生正在设计一种设备，用于监测人在跑步机上的心率。当达到目标心率时，设备会通知受试者。对于中等活跃人群，目标心率（THR）的简单计算公式为 THR = (220 - A) * 0.6，其中 A 为该人的年龄。编写一个函数，计算并返回 THR。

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

### 31) 可以使用斯特林公式来近似计算阶乘：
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

### 32) 工厂生产 n 个单位（n 为整数）特定产品的成本由以下方程给出：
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

### mfgcost.m

```
% Prompts the user for the number of units, calls a function
% to calculate the cost for producing that many units, and
% prints this result
n = input('Enter the number of units: ');
costPerN = costn(n);
fprintf('The cost for %d units will be ',n)
fprintf('$%.2f\n', costPerN)
```

### costn.m

```
function out = costn(n)
% Calculates the cost of manufacturing n
% units of a product
% Format of call: costn(n)
% Returns cost as 5*n^2-44*n+11
out = 5*n^2 - 44*n + 11;
end
```

### 33) 换算取决于温度和其他因素，但近似认为 1 英寸的雨量相当于 6.5 英寸的雪量。编写一个脚本，提示用户输入英寸雨量，调用一个函数返回等效的雪量，并打印结果。同时编写该函数！

### Ch2Ex33.m

```
% Prompt the user for a number of inches of rain
% and call a function to calculate the
% equivalent amount of snow
rain = input('How much rain in inches: ');
snow = rainToSnow(rain);
fprintf('% .1f inches of rain would be ', rain)
fprintf('%.1f inches of snow\n', snow)
```

### rainToSnow.m

```
function outsnow = rainToSnow(rain)
% Calculate equivalent amount of snow
% given rainfall in inches
% Format of call: rainToSnow(rain)
```

