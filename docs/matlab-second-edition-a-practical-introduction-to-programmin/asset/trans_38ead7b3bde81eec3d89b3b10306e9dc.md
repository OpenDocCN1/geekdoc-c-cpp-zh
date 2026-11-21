

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_448_0.png)

图 14.9 使用 image 显示的 JPEG 文件图像

可以通过操作矩阵中的数字来更改图像。例如，将每个数字乘以 0.75 会使值的范围从 0 到 255 变为 0 到 191。由于较大的数字更亮，这会使像素中的色调变暗，如图 14.10 所示。

```
>> dimmer = 0.75*myimage1;
>> image (dimmer)
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_448_1.png)

图 14.10 通过操作矩阵变暗的图像

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_449_0.png)

图 14.11 创建此真彩色矩阵

### 练习 14.3

创建图 14.11 中所示的 3 x 3（x 3）真彩色矩阵（轴为默认值）。

## 14.3 图形用户界面简介

图形用户界面，或称 GUI，本质上是允许用户使用图形界面（如推按钮、滑块、单选按钮、切换按钮、弹出菜单等）进行输入的对象。GUI 是面向对象编程的一个示例，其中存在层次结构。例如，父对象可能是 Figure 窗口，其子对象将是推按钮和文本框等图形对象。

父用户界面对象可以是 figure、uipanel 或 uibuttongroup。figure 是由 figure 函数创建的 Figure 窗口。uipanel 是将用户界面对象分组在一起的一种方式（“ui”代表用户界面）。uibuttongroup 是将按钮（包括单选按钮和切换按钮）分组在一起的一种方式。

在 MATLAB 中，创建 GUI 有两种基本方法：从头开始编写 GUI 程序，或使用内置的图形用户界面开发环境（GUIDE）。GUIDE 允许用户以图形方式布局 GUI，MATLAB 会自动为其生成代码。但是，要理解和修改此代码，理解底层编程概念非常重要。因此，本节将侧重于编程方法论。

Figure 窗口是任何 GUI 的父对象。仅调用 figure 函数就会打开一个空白 Figure 窗口。将此 Figure 窗口的句柄赋值给变量，然后使用 get 函数将显示默认属性。这些属性（如窗口颜色、屏幕上的位置等）可以使用 set 函数或在最初调用 figure 函数时进行更改。例如，

```
>> f = figure;
```

会在屏幕顶部附近打开一个灰色的 figure 框，如图 14.12 所示。

其部分属性摘录如下：

```
>> get(f)
    Color = [ 0 8 0 8 8]
    Colormap = (64 by 3) double array
    Position = [360 502 560 420]
    Units = pixels
    Children = []
    Visible = on
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_450_0.png)

图 14.12 屏幕内 figure 的位置

位置向量指定 `[left bottom width height]`。前两个数字（left 和 bottom）是 figure 框左下角距离显示器屏幕左下角的距离（先从左，再从下）。最后两个数字是 figure 框本身的宽度和高度。所有这些均以默认单位像素为单位。

‘Visible’ 属性 “on” 表示可以看到 Figure 窗口。但是，在创建 GUI 时，通常的做法是创建父 Figure 窗口但将其设为不可见。然后，将所有用户界面对象添加到其中并设置属性。完成所有操作后，使 GUI 可见。

大多数用户界面对象使用 **uicontrol** 函数创建。‘Style’ 属性定义对象类型，作为字符串。例如，‘text’ 是静态文本框的 Style，通常用作 GUI 中其他对象的标签或用于说明。

以下示例创建一个仅包含 Figure 窗口中静态文本框的 GUI。首先创建 figure 但将其设为不可见。颜色为白色，并给定一个位置。将此 figure 的句柄存储在变量中，允许脚本稍后引用它，例如设置属性。使用 **uicontrol** 函数创建文本框、定位它（向量指定 Figure 窗口内部的 [left bottom width height]），并在其中放入一个字符串。

请注意，位置是在 Figure 窗口内，而不是在屏幕内。在 figure 顶部放置一个名称。**movegui** 函数将 GUI（figure）移动到屏幕中央。最后，完成所有操作后，使 GUI 可见。

```
simpleGui.m

function simpleGui
% simpleGui creates a simple GUI with just a static text box
% Format: simpleGui or simpleGui()

% Create the GUI but make it invisible for now while
% It is being initialized
f = figure('Visible', 'off','Color','white','Position',...
   [300, 400, 450,250]);
htext = uicontrol('Style', 'text','Position', ...
   [200,50, 100, 25] ,'String','My First GUI string');

% Put a name on it and move to the center of the screen
set(f, 'Name', 'Simple GUI')
movegui(f,'center')

% Now the GUI is made visible
set(f,'Visible','on');
end
```

图 14.13 所示的 Figure 窗口将出现在屏幕中央。静态文本框不需要与用户交互。

在下一个示例中，我们将允许用户在可编辑文本框中输入字符串，然后 GUI 会将用户的字符串以红色打印出来。在此示例中，将有用户交互。首先用户必须输入一个字符串，一旦发生这种情况，用户在可编辑文本框中的输入将不再显示，而是用户输入的字符串将以较大的红色字体显示在静态文本框中。当用户的操作（称为 *事件*）引起响应时，会调用或触发 *回调函数*。这是 GUI 函数内的 *嵌套函数*。此示例的算法如下：

- 创建 Figure 窗口，但将其设为不可见。
- 将 figure 的颜色设为白色，添加标题，并将其移动到屏幕中央。
- 创建一个带有输入字符串说明的静态文本框。
- 创建一个可编辑文本框。
  - 其 Style 为 'edit'。
  - 必须指定回调函数，因为用户输入字符串需要响应（使用嵌套函数的函数句柄）。
- 使 GUI 可见，以便用户可以看到说明并输入字符串。
- 输入字符串后，将调用回调函数 callbackfn。请注意，在函数标题中，有两个输入参数 source 和 eventdata。输入参数 source 指的是调用它的 uicontrol 对象的句柄；eventdata 可以在结构体中存储用户执行操作的信息（例如，按键）。
- 嵌套函数 callbackfn 的算法如下：
  - 将先前的 GUI 对象设为不可见。
  - 获取用户输入的字符串。（注：可以使用 source 或函数句柄名称 htext 来引用输入字符串的对象。）
  - 创建一个静态文本框，以较大字体以红色打印字符串。
  - 使此新对象可见。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_452_0.png)

图 14.13 带有静态文本框的简单 GUI

```
guiWithEditbox.m
function guiWithEditbox
% guiWithEditbox has an editable text box
% and a callback function that prints the user's
% string in red

% Format: guiWithEditbox or guiWithEditbox ()

% Create the GUI but make it invisible for now
f = figure ('Visible', 'off','Color','white','Position',...
   [360, 500, 800, 600] );

% Put a name on it and move it to the center of the screen
set (f, 'Name', 'GUI with editable text')
movegui (f,'center')

% Create two objects: a box where the user can type and
% edit a string and also a text title for the edit box
hstedit = uicontrol ('Style','text',...
   'BackgroundColor', 'white',...
   'Position',[100,425,400, 55] ...
   'String', 'Enter your string here');

huitedit = uicontrol ('Style','edit',...
   'Position',[100, 400, 400, 40] ...
   'Callback','@callbackfn');

% Now the GUI is made visible
set (f,'Visible','on');

% Call back function
function callbackfn(source,eventdata)
   % callbackfn is called by the 'Callback' property
   % in the editable text box
   set ([hstedit huitedit] ,'Visible','off');
   % Get the string that the user entered and print
   % it in big red letters
   printstr = get (huitedit,'String');
   hstr = uicontrol ('Style','text',...
      'BackgroundColor', 'white',...
      'Position',[100,400,400,55] ...
      'String',printstr,...
      'ForegroundColor','Red','FontSize',30 );
   set (hstr,'Visible','on')
end
end
```

当 Figure 窗口首次设为可见时，将显示静态文本和可编辑文本框。在此示例中，用户输入了“hi and how are you？”请注意，要输入字符串，用户必须先在可编辑文本框中单击鼠标。用户输入的字符串如图 14.14 所示。

用户输入字符串并按下 Enter 键后，将执行回调函数；结果如图 14.15 所示。

现在，我们将向 GUI 添加一个推按钮。这一次，用户将输入一个字符串，但回调函数将在推按钮被按下时调用。

