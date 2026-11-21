

```matlab
function guiWithTwoPushbuttons.m

% guiWithTwoPushbuttons has two pushbuttons, each
% of which has a separate callback function
% Format: guiWithTwoPushbuttons

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible','off','Color','white',...
    'Position',[360, 500, 400, 400] );
set(f,'Name','GUI with 2 pushbuttons')
movegui( f,'center')

% Create a pushbutton that says "Push me!!"
hbutton1 = uicontrol('Style','pushbutton','String',...
    'Push me!!','Position',[150,275,100,50] ...
    'Callback',@callbackfn1);

% Create a pushbutton that says "No, Push me!!"
hbutton2 = uicontrol('Style','pushbutton','String',...
    'No, Push me!!','Position',[150,175,100,50] ...
    'Callback',@callbackfn2);

% Now the GUI is made visible
set(f,'Visible','on');

% Call back function for first button
function callbackfn1(source,eventdata)
% callbackfn is called by the 'Callback' property
% in the first pushbutton
    set([hbutton1 hbutton2],'Visible','off');
    hstr = uicontrol('Style','text',...
        'BackgroundColor','white','Position',...
        [150,200,100,100],'String','!!!!!',...
        'ForegroundColor','Red','FontSize',30);
    set(hstr,'Visible','on');
end

% Call back function for second button
function callbackfn2(source,eventdata)
% callbackfn is called by the 'Callback' property
% in the second pushbutton
    set([hbutton1 hbutton2],'Visible','off');
    hstr = uicontrol('Style','text',...
        'BackgroundColor','white',...
        'Position',[150,200,100,100],...
        'String','****',...
        'ForegroundColor', 'Blue', 'FontSize', 30);
    set(hstr, 'Visible', 'on')
end
end
```

如果按下第一个按钮，将调用第一个回调函数，这将生成图 14.23 中的图像。

图表和图像可以嵌入 GUI 中。在下一个示例中，guiSliderPlot 显示从 0 到滑块条值的 sin(x) 图表。坐标轴定位在 Figure 窗口中，然后当滑块移动时，回调函数会绘制图表。注意 'Units' 属性的使用：当设置为 'normalized' 时，Figure 窗口可以调整大小，所有对象都会相应调整大小。

```matlab
function guiSliderPlot.m
% guiSliderPlot
% It plots sin(x) from 0 to the value of the slider
% Format: guisliderPlot
f = figure('Visible', 'off', 'Position', ...
    [360, 500, 400, 400]);
% Minimal and maximum values for slider
minval = 0;
maxval = 4*pi;
% Create the slider object
sln = uicontrol('Style', 'slider', 'Position', [140, 280, 100, 50], ...
    'Min', minval, 'Max', maxval, 'Callback', @callbackfn);
% Text boxes to show the min and max values and slider value
hmintext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [90, 285, 40, 15], 'String', num2str(minval));
hmaxtext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [255, 285, 40, 15], 'String', num2str(maxval));
hstext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [170, 340, 40, 15], 'Visible', 'off');
% Create axes handle for plot
axhan = axes('Units', 'Pixels', 'Position', [100, 50, 200, 200]);
set(f, 'Name', 'Slider Example with sin plot')
movegui(f, 'center')
set([sln, hmintext, hmaxtext, hstext, axhan], 'Units', 'normalized')
set(f, 'Visible', 'on')
% Call back function displays the current slider value & plots sin
function callbackfn(source, eventdata)
% callbackfn is called by the 'Callback' property
% in the slider
num=get(sln,'Value');
set(hstext,'Visible','on','String',num2str(num))
x = 0:num/50:num;
y = sin(x);
plot(x,y);
end
end
```

图 14.24 显示了窗口的初始配置，带有滑块条、左右两侧显示最小值和最大值的静态文本框，以及位于下方的坐标轴。

滑块条移动后，回调函数会绘制从 0 到滑块条位置的 sin(x)，如图 14.25 所示。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_463_0.png)

图 14.24 坐标轴定位在 GUI 中

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_464_0.png)

图 14.25 GUI Figure 窗口中显示的图表

下一个示例说明了几个功能：单选按钮、将对象分组（在此示例中为按钮组），以及在设置位置时使用归一化单位。GUI 使用两个单选按钮向用户提供颜色选择，任何给定时间只能按下其中一个。GUI 在单选按钮右侧以所选颜色打印一个字符串。

函数 **uibuttongroup** 创建一种用于将按钮分组的机制。由于任何给定时间只能选择一个按钮，因此有一种名为 **SelectionChangeFcn** 的回调函数，在选择按钮时会调用它。

该函数使用 'SelectedObject' 属性从按钮组中获取所选按钮。然后根据此选择颜色。该属性最初设置为空向量，因此未选择任何按钮；默认情况下将选择第一个按钮。

对象的 'Units' 属性设置为 'Normalized'，这意味着位置不是以像素指定，而是作为 Figure 窗口的百分比。这允许调整 Figure 窗口的大小。

```matlab
guiWithButtongroup.m
function guiWithButtongroup
% guiWithButtongroup has a button group with 2 radio buttons
% Format: guiWithButtongroup

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 400, 400]);

% Create a button group
group = uibuttongroup('Parent', f, 'Units', 'Normalized', ...
    'Position', [.2 .5 .4 .4], 'Title', 'Choose Color', ...
    'SelectionChangeFcn', @whatodo);

% Put two radio buttons in the group
toph = uicontrol (group, 'Style', 'radiobutton', ...
    'String', 'Blue', 'Units', 'Normalized', ...
    'Position', [.2 .7 .4 .2]);

both = uicontrol (group, 'Style', 'radiobutton', ...
    'String', 'Green', 'Units', 'Normalized', ...
    'Position', [.2 .4 .4 .2]);

% Put a static text box to the right
texth = uicontrol ('Style', 'text', 'Units', 'Normalized', ...
    'Position', [.6 .5 .3 .3], 'String', 'Hello', ...
    'Visible', 'off', 'BackgroundColor', 'white');

set (group, 'SelectedObject', []) % No button selected yet

set (f, 'Name', 'GUI with button group')
movegui (f, 'center')
% Now the GUI is made visible
set (f, 'Visible', 'on')

function whatodo (source, eventdata)
% whatodo is called by the 'SelectionChangeFcn' property
% in the button group

which = get (group, 'SelectedObject');

if which == toph
    set (texth, 'ForegroundColor', 'blue')
else
    set (texth, 'ForegroundColor', 'green')
end

set (texth, 'Visible', 'on')
end
end
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_466_0.png)

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_466_1.png)

图 14.26 显示了 GUI 的初始配置：按钮组已就位，按钮也已就位（但未选择任何按钮）。

选择单选按钮后，SelectionChangeFcn 会为字符串选择颜色，该字符串将如图 14.27 所示打印在右侧的静态文本框中。

uibuttongroup 函数专门用于将按钮分组；其他按钮也可以使用 uipanel 函数以类似方式分组。

## 总结

## 常见陷阱

- 混淆真彩色图像和 colormap 图像。
- 忘记 uicontrol 对象的位置在 Figure 窗口内，而不是在屏幕内。

## 编程风格指南

- 在创建 GUI 时使其不可见，以便所有内容一次性变得可见。

### MATLAB 函数和命令

| | | |
|---|---|---|
| chirp | laughter | train |
| gong | splat | handel |

| sound | colormap | uibuttongroup |
| --- | --- | --- |
| wavread | jet | uicontrol |
| wavrecord | image | movegui |
| wavwrite | imread | |
| wavplay | uipanel | |

## 练习

- 1. 加载两个内置 MAT-文件声音文件（例如，`gong` 和 `chirp`）。将声音向量存储在两个单独的变量中。确定如何连接这些声音，以便 sound 函数会立即依次播放它们；在此处填空：
  `sound( , 8192)`

- 2. 以下函数 `playsound` 播放一个内置声音。该函数具有一个存储名称的单元数组。调用函数时，会传递一个整数，作为该单元数组中的索引，指示要播放的声音。默认值为 'train'，因此如果用户传递无效索引，则使用默认值。将加载相应的 MAT-文件。如果用户传递第二个参数，则为应以其播放声音的频率（否则，将使用默认频率）。该函数打印即将播放的声音及其频率，然后实际播放该声音。你需要填写以下函数的其余部分。以下是调用示例（此处无法听到，但会播放声音！）：

  ```
  >> playsound(-4)
  You are about to hear train at frequency 8192.0
  >> playsound(2)
  You are about to hear gong at frequency 8192.0
  >> playsound(3, 8000)
  You are about to hear laughter at frequency 8000.0
  ```

  ```matlab
  function playsound(caind, varargin)
  %This function plays a sound

  soundarray = { 'chirp', 'gong', 'laughter', 'splat', 'train' };
  if caind < 1 || caind > length(soundarray)
      caind = length(soundarray);
  end
  mysound = soundarray{caind};
  eval(['load ' mysound])
  % Fill in the rest
  ```

- 3. 编写一个脚本，使用 colormap 创建图 14.28 中显示的图像。

