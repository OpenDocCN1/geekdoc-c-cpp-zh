

```
% Format: plotxywithcell (x,fn handle, cell array)
lenrca = length (rca);
y = fnhan (x);
for i = 1:lenrca
    subplot (1,lenrca,i)
    fnh = str2func (rca {i} );
    fnh (x,y)
    title (upper (rca {i} ))
    xlabel ( 'x' )
    ylabel (func2str (fnhan))
end
end
```

例如，该函数可以如下调用：

```
>> anfn = @ (x) x .^ 2;
>> x = 1:2:9;
>> rca = {'bar', 'area', 'plot'};
>> plotxywithcell (x, anfn, rca)
```

该函数具有通用性，适用于单元数组中存储的任意数量的图表类型。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_357_0.png)

### 图 11.28 子图显示不同文件类型及其名称作为标题

## 11.6.2 绘制文件数据

通常需要从文件中读取数据并绘制图表。通常，这需要知道文件的格式。例如，假设一家公司有两个部门，A 和 B。假设文件 ab11.dat 包含四行，分别是 2011 年每个季度两个部门的销售额（单位：百万）。例如，文件可能如下所示（格式将完全如此）：

```
A5.2B6.4
A3.2B5.5
A4.4B4.3
A4.5B2.2
```

以下脚本读取数据，并在一个图形窗口中将数据绘制为柱状图。如果文件打开不成功或文件关闭不成功，脚本将打印错误消息。axis 命令用于强制 x 轴范围从 0 到 3，y 轴范围从 0 到 8，从而得到此处所示的坐标轴。默认情况下，数字 1 和 2 会显示在 x 轴上，而不是部门标签 A 和 B。set 函数将 XTickLabel 属性更改为使用单元数组 labels 中在 x 轴刻度上的字符串；gca 返回当前图形中坐标轴的句柄（它代表“获取当前坐标轴”）。

```
plotdivab.m
% Reads data figures for 2 divisions of a company one
% line at a time as strings, and plots the data
fid = fopen('ab11.dat');
if fid == -1
    disp('File open not successful')
else
    for i = 1:4
        % Every line is of the form A#B#; this separates
        % the characters and converts the #'s to actual
        % numbers
        aline = fgetl(fid);
        aline = aline(2:length(aline));
        [compa rest] = strtok(aline, 'B');
        compa = str2num(compa);
        compb = rest(2:length(rest));
        compb = str2num(compb);
    end
    % Data from every line is in a separate subplot
    subplot(1,4,i)
    bar([compa, compb])
    set(gca, 'XTickLabel', { 'A', 'B' })
    axis([0 3 0 8])
    ylabel('Sales (millions)')
    title(sprintf('Quarter %d',i))
end
closeresult = fclose(fid);
if closeresult ~= 0
    disp('File close not successful')
end
end
```

运行此脚本会生成图 11.27 所示的子图。

另一个示例是，名为 compsales.dat 的数据文件存储了公司各部门的销售额（单位：百万）。文件中的每一行都存储销售数字，后跟部门名称的缩写，格式如下：

- 5.2 X
- 3.3 A
- 5.8 F
- 2.9 O

图 11.28 之后的脚本使用 textscan 函数将此信息读入单元数组，然后使用 subplot 生成一个图形窗口，以柱状图和饼图的形式显示信息。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_359_0.png)

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_360_0.png)

### 图 11.28 来自文件数据的带标签柱状图和饼图

```
compsalesbarpie.m
% Reads open files and plots as a bar chart and a pie chart
fid = fopen('compsales.dat');

if fid == -1
    disp('File open not successful')
else
    % Use textscan to read the numbers and division codes
    % into separate elements in a cell array
    filecell = textscan(fid, '%f %s');
    % plot the bar chart with the division codes on the x ticks
    subplot(1,2,1)
    bar(filecell{1})
    xlabel('Division')
    ylabel('Sales (millions)')
    set(gca, 'XTickLabel', filecell{2})
    % plot the pie chart with the division codes as labels
    subplot(1,2,2)
    pie(filecell{1}, filecell{2})
    title('Sales in millions by division')
    closeresult = fclose(fid);
    if closeresult ~= 0
        disp('File close not successful')
    end
end
```

## 摘要

### 常见陷阱

- 忘记 subplot 按行而非按列对图进行编号
- 未意识到 subplot 函数仅在图形窗口中创建一个矩阵。然后必须使用任何类型的绘图函数将该矩阵的每个部分填充为图
- 过早关闭图形窗口——只有在图形窗口仍然打开时，才能设置属性！

### 编程风格指南

- 始终为图添加标签
- 仔细选择图表类型，以突出最相关的信息

| subplot | plot3 | sphere |
| --- | --- | --- |
| barh | bar3 | cylinder |
| area | bar3h | colorbar |
| stem | pie3 | line |
| hist | comet3 | rectangle |
| pie | stem3 | text |
| comet | spiral | get set |
| movie | mesh | patch |
| getframe | surf | image |

## 练习

- 1. 创建一个包含 10 个数字的数据文件。编写一个脚本，从文件加载向量，并使用 subplot 在同一个图形窗口中用这些数据绘制面积图和茎图。（注：不需要循环。）提示用户为每个图输入标题。

- 2. 使用 subplot 显示 sin 和 cos 函数之间的差异。创建一个在 -2*pi 到 2*pi 范围内包含 100 个线性间隔点的 x 向量，然后创建两个用于 sin(x) 和 cos(x) 的 y 向量。在 2 x 1 子图中，使用 plot 函数显示它们，并添加适当的标题。

- 3. 生物医学工程师正在为糖尿病患者开发胰岛素泵。为此，了解餐后胰岛素如何从体内清除非常重要。任意时刻 t 的胰岛素浓度由以下方程描述：

C = C_0 e^{-30t/m}

其中 C_0 为胰岛素初始浓度，t 为时间（分钟），m 为人体重量（千克）。编写一个脚本，以图形方式显示人体重量如何影响胰岛素从体内清除所需的时间。

该脚本将在一个 2 x 1 子图中显示两个受试者的胰岛素浓度——一名体重 120 磅，另一名体重 300 磅。对于两者，时间应从 0 分钟以 0.1 分钟的步长递增至 40 分钟，初始浓度应为 85。每个子图将显示随时间变化的浓度，且人体重量应显示在标题中。换算系数为 1 lb = 0.4536 kg。为了更好地比较，两个图应使用一致的坐标轴。

- 4. 编写一个名为 submin 的函数，它接收两个函数句柄作为输入参数，并在一个图形窗口中显示这两个函数的图，标题中包含函数名。使用默认坐标轴。该函数将创建一个从 1 到 n 的 x 向量（其中 n 是 4 到 10 范围内的随机整数）。例如，如果函数如下调用：

```
>> subfnfn (@sqrt, @exp)
```

且 n 的随机整数为 9，则图形窗口将如图 11.29 所示的图像。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_362_0.png)

### 图 11.29 使用函数句柄的子图

已将海量温度数据积累并存储在文件中。为了能够筛选这些数据并深入了解全球温度变化，可视化信息通常很有用。

- 5. 名为 avehighs.dat 的文件存储了三个地点一年中每个月的平均最高气温（取整数）。文件中有三行；每行存储地点编号，后跟 12 个温度值（可假设此格式）：

```
432 33 37 42 45 53 72 82 79 66 55 46 41
777 29 33 41 46 52 66 77 88 86 85 48 39
567 55 62 68 72 75 79 83 89 85 80 77 65
```

编写一个脚本，读取这些数据并在一个图形窗口中分别绘制三个地点的温度。必须使用 for 循环来完成此任务。例如，如果数据如上一个数据块所示，图形窗口将如图 11.30 所示。坐标轴标签和标题应如图所示。

- 6. 2006 年四个季度两个不同部门的销售额（单位：百万）存储在向量变量中，例如如下所示：

```
div1 = [4.2 3.8 3.7 3.8] ;
div2 = [2.5 2.7 3.1 3.3] ;
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_363_0.png)

### 图 11.30 使用 for 循环显示文件数据的子图

