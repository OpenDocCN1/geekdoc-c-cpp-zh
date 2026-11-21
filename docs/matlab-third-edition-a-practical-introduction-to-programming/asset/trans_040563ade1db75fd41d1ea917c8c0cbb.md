

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_447_0.png)

## 图 13.39 亮度感知示意图

创建了两个 $3 \times 3$ 矩阵。使用 **subplot** 将两幅图像并排显示（此处显示的坐标轴为默认值）。使用 RGB 方法。

- 14. 将一个 JPEG 文件放入当前文件夹。使用 **imread** 将其加载到矩阵中。分别计算并打印矩阵中红、绿、蓝分量的 **mean**，以及每个分量的标准差。

- 15. 某些图像采集系统不够准确，其结果是 **带噪声的** 图像。要观察此效果，请将一个 JPEG 文件放入当前文件夹并使用 **imread** 加载它。然后，通过向该矩阵中的每个元素随机添加或减去一个值 $n$ 来创建一个新的图像矩阵。尝试不同的 $n$ 值。创建一个脚本，使用 **subplot** 将两幅图像并排显示。

- 16. 图像的 **动态范围** 是图像中颜色的范围（从最小值到最大值）。将一个 JPEG 文件放入当前文件夹。将图像读入矩阵。使用内置函数 **min** 和 **max** 确定动态范围并打印该范围。请注意，如果图像是真彩色图像，则矩阵将是 3D 的；因此，需要将函数嵌套三次才能得到总体最小值和最大值。

- 17. 将一个 JPEG 文件放入当前文件夹。键入以下脚本，使用您自己的 JPEG 文件名。

```
I1 = imread('xx.jpg');
[r c h] = size(I1);
Inew(:,:,:) = I1(:,c:-1:1,:);
figure(1)
subplot(2,1,1)
image(I1);
subplot(2,1,2)
image(Inew);
```

确定脚本的功能。在脚本中添加注释，逐步解释它。

- 18. 编写一个函数，在 Figure 窗口中间附近创建一个带有一个静态文本框的简单 GUI。在字符串中放入您的姓名，并将文本框的背景色设置为白色。

- 19. 编写一个函数，在 Figure 窗口中间附近创建一个带有一个可编辑文本框的 GUI。在字符串中放入您的姓名。GUI 应具有一个回调函数，该函数将用户的字符串打印两次，上下排列。

- 20. 编写一个函数，创建一个用于计算矩形面积的 GUI。它应具有用于长度和宽度的编辑文本框，以及一个推按钮，用于计算面积并在静态文本框中打印结果。

- 21. 编写一个函数，创建一个带有 GUI 的简单计算器。GUI 应具有两个可编辑文本框，用户在其中输入数字。应有四个推按钮来显示四种运算（+、-、*、/）。当按下四个推按钮之一时，运算类型应显示在两个可编辑文本框之间的静态文本框中，运算结果应显示在一个静态文本框中。如果用户尝试除以零，则在静态文本框中显示错误消息。

- 22. 修改本章中的任何示例 GUI，以使用归一化单位而不是像素。

- 23. 修改任何示例 GUI，以使用 'HorizontalAlignment' 属性将编辑文本框中的文本左对齐。

- 24. 修改文本中的 `gui_slider` 示例，在回调函数中包含一个 **持久的** 计数变量，用于计算滑块被移动的次数。该计数应显示在右上角的静态文本框中，如图 13.40 所示。

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_448_0.png)

## 图 13.40 带计数的滑块

- 25. 风寒指数（WCF）衡量在给定空气温度 T（华氏度）和风速 V（英里/小时）下感觉有多冷。公式大约为 WCF = 35.7 + 0.6 T - 35.7(V^0.16) + 0.43 T(V^0.16)。编写一个 GUI 函数，用于显示温度和风速的滑块。GUI 将计算给定值的 WCF 并在文本框中显示结果。为两个滑块选择适当的最小值和最大值。

- 26. 编写一个 GUI 函数，以图形方式演示 **for** 循环和 **while** 循环之间的区别。该函数将有两个推按钮：一个标有 'for'，另一个标有 'while'。有两个独立的回调函数，分别与每个推按钮相关联。与 'for' 按钮关联的回调函数打印整数 1 到 5，使用 `pause(1)` 在每个整数之间暂停 1 秒，然后打印 'Done'。与 'while' 按钮关联的回调函数从整数 1 开始打印整数，并且也在每个整数之间暂停。但是，该函数还有一个标有 'mystery' 的推按钮。该函数将继续打印整数，直到按下 'mystery' 按钮，然后打印 'Finally!'。

- 27. 编写一个函数，创建一个 GUI，其中绘制 cos(x) 的图。应有两个可编辑文本框，用户可以在其中输入 x 的范围。

- 28. 编写一个函数，创建一个 GUI，其中绘制一个图。使用按钮组允许用户在多个要绘制的函数中进行选择。

- 29. 阅读以下 GUI 函数，并回答下面关于它的问题。

```
function bgqui
f = figure('Visible', 'off','color','white','Position'....
[360, 500, 400,400]);
num1 = 0;
num2 = 0;
group = uibuttongroup('Parent',f,'Units', 'Normalized'....
'Position',[3 .6 .3 .3], 'Title', 'Choose'....
'SelectionChangeFcn',@whattodo);
h1 = uicontrol(group,'Style','radiobutton'....
'String', 'Add', 'Units', 'Normalized'....
'Position', [.2 .7 .6 .2]);
h2 = uicontrol(group,'Style', 'radiobutton'....
'String', 'Subtract', 'Units', 'Normalized'....
'Position',[.2 .3 .6 .2]);
nh1 = uicontrol('Style','edit','Units','Normalized'....
'Position',[.1 .2 .2 .2], 'String',num2str(num1)....
'BackgroundColor','white');
nh2 = uicontrol('Style','edit','Units','Normalized'....
'Position',[.4 .2 .2 .2], 'String',num2str(num2)....
'BackgroundColor','white');
nh3 = uicontrol('Style', 'text','Units','Normalized'....
'Position',[.7 .1 .2 .2],'String',num2str(0)....
'BackgroundColor','white');
set(group,'SelectedObject',[])
set(f, 'Name', 'Exam GUI')
movegui(f,'center')
set(f,'Visible','on')
function whattodo(source, eventdata)
which = get(group,'SelectedObject');
num1 = str2num(get(nh1, 'String'));
num2 = str2num(get(nh2, 'String'));
if which == h1
set(nh3,'String', num2str(num1+num2))
else
set(nh3, 'String',num2str(num1-num2))
end
end
end
```

- (a) 用英语非常基本地描述此 GUI 的功能。
- (b) 什么调用嵌套函数 `whattodo`？
- (c) 最初选中哪个单选按钮？
- (d) 底部单选按钮上的字符串写的是什么？

- **30.** 编写一个 GUI 函数，用于创建一个 `rectangle` 对象。GUI 顶部有一个范围从 2 到 10 的滑块。滑块的值决定 `rectangle` 的宽度。您需要为矩形创建坐标轴。在回调函数中，使用 `cla` 清除当前坐标轴的子项，以便可以查看更细的矩形。

- **31.** 将两个不同的 JPEG 文件放入当前文件夹。将两者读入矩阵变量。要叠加图像，如果矩阵大小相同，则元素可以简单地逐元素相加。但是，如果它们大小不同，一种处理方法是将较大的矩阵裁剪为与较小的矩阵相同的大小，然后将它们相加。编写一个脚本来执行此操作。

在随机游走中，每次迈出一"步"时，都会随机选择一个方向。将随机游走作为图像观察其演变过程非常有趣。然而，随机游走实际上有非常实际的应用；它们可以用于模拟各种事件，例如森林大火的蔓延或树枝状晶体的生长。

- **32.** 以下函数使用矩阵模拟"随机游走"，以存储随机游走的进展。最初，所有元素都初始化为 1。然后，选择"中间"元素作为随机游走的起点；在该元素中放置一个 2。（请注意，这些数字最终将表示颜色。）然后，从这个起点开始，随机选择当前元素旁边的另一个元素，并递增该元素中存储的 `color`；此过程重复，直到到达矩阵的边缘之一。每次为下一个元素选择一个元素时，都是通过随机地对每个坐标（x 和 y）加 1 或减 1，或者保持不变来完成的。返回的结果矩阵是一个 n 乘 n 的矩阵。

```
function walkmat = ranwalk(n)
walkmat = ones(n);
x = floor(n/2);
y = floor(n/2);
color = 2;
walkmat(x,y) = color;
while x ~= 1 && x ~= n && y ~= 1 && y ~= n
    x = x + randi([-1 1]);
    y = y + randi([-1 1]);
    color = color + 1;
    walkmat(x,y) = mod(color,65);
end
```

