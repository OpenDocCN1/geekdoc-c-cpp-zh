

```
hstext = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[120,100,40,40],'Visible','off');
set(f,'Name','Slider Example')
movegui(f,'center')
set(f,'Visible','on');
% Call back function displays the current slider value
function callbackfn(source,eventdata)
    % callbackfn is called by the 'Callback' property
    % in the slider
    num=get(slhan,'Value');
    set(hstext,'Visible','on','String',num2str(num))
end
end
```

调用该函数会显示图 14.19 中所示的初始配置。
然后，当用户通过滑动条或点击箭头进行交互时，滑块的当前值会显示在其下方，如图 14.20 所示。

## 练习 14.5

使用帮助浏览器查找控制滑块增量值的属性，并修改 guiSlider 函数，使其以 0.5 的增量移动，无论是使用箭头还是滑块。

可以让多个对象调用或触发同一个回调函数。例如，函数 guiMultiplierF 包含两个可编辑的文本框（用于输入要相乘的数字）以及一个显示“乘我！”的推按钮，如图 14.21 所示。三个静态文本框分别显示‘x’、‘=’和乘法结果。回调函数同时关联到推按钮和第二个可编辑文本框。回调函数使用输入参数 source 来确定是哪个对象调用了它；如果由可编辑文本框调用，则以红色显示乘法结果；如果由推按钮调用，则以绿色显示乘法结果。

![](img/bc8d48fdf2085fada03ec857f02d9145_461_0.png)

图 14.19 带滑块的 GUI
图 14.20 显示滑块结果的 GUI
图 14.21 乘法器 GUI

```
guiMultiplierF.m

function guiMultiplierF
% guiMultiplierF has 2 edit boxes for numbers and
% multiplies them
% Format: guiMultiplierF or guiMultiplierF()

f = figure('Visible', 'off','Color','white','Position',...
    [360, 500, 300, 300]);
firstnum = 0;
secondnum = 0;
product = 0;

hstext = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[120,150,40,40], 'String','X');
hstext2 = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[200,150,40,40], 'String','=');
hstext3 = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[240,150,40,40], 'Visible','off');
huitext = uicontrol('Style','edit','Position',[80,170,40,40],...
    'String',num2str(firstnum));
huitext2 = uicontrol('Style','edit','Position',[160,170,40,40],...
    'String',num2str(secondnum),...
    'Callback',@callbackfn);

set(f,'Name','GUI Multiplier')
movegui(f,'center')

hbutton = uicontrol('Style','pushbutton',...
    'String', 'Multiply me!',...
    'Position',[100,50,100,50], 'Callback',@callbackfn);

set(f,'Visible','on');

function callbackfn(source,eventdata)
% callbackfn is called by the 'Callback' property
% in either the second edit box or the pushbutton

firstnum=str2num(get(huitext,'String'));
secondnum=str2num(get(huitext2,'String'));
set(hstext3,'Visible','on',...
'String',num2str(firstnum*secondnum))
if source == hbutton
set(hstext3,'ForegroundColor','g')
else
set(hstext3,'ForegroundColor','r')
end
end
```

GUI 函数也可以有多个回调函数。在示例 guiWithTwoPushbuttons 中，有两个可点击的按钮（见图 14.22）。每个按钮都关联一个唯一的回调函数。如果点击顶部按钮，其回调函数会打印红色感叹号（如图 14.23 所示）。如果点击底部按钮，其回调函数会打印蓝色星号。

![](img/bc8d48fdf2085fada03ec857f02d9145_463_0.png)

图 14.22 带有两个推按钮和两个回调函数的 GUI

![](img/bc8d48fdf2085fada03ec857f02d9145_463_1.png)

图 14.23 第一个回调函数的结果

```
function guiWithTwoPushbuttons.m
function guiWithTwoPushbuttons
% guiWithTwoPushbuttons has two pushbuttons, each
% of which has a separate callback function
% Format: guiWithTwoPushbuttons

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off','Color','white',...
    'Position', [360, 500, 400, 400] );
set(f,'Name','GUI with 2 pushbuttons')
movegui( f, 'center')

% Create a pushbutton that says "Push me!!"
hbutton1 = uicontrol('Style','pushbutton','String',...
    'Push me!!', 'Position',[150,275,100,50], ...
    'Callback',@callbackfn1);

% Create a pushbutton that says "No, Push me!!"
hbutton2 = uicontrol('Style','pushbutton','String',...
    'No, Push me!!', 'Position',[150,175,100,50], ...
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
        'String','****', ...
        'ForegroundColor', 'Blue', 'FontSize', 30);
    set(hstr, 'Visible', 'on')
end
end
```

如果点击第一个按钮，将调用第一个回调函数，从而生成图 14.23 中的图像。

图表和图像可以嵌入 GUI 中。在下一个示例中，guiSliderPlot 显示从 0 到滑块条值的 sin(x) 图表。坐标轴定位在 Figure 窗口内，然后当滑块移动时，回调函数会绘制图表。请注意 'Units' 属性的用法：当设置为 'normalized' 时，Figure 窗口可以调整大小，所有对象都会相应调整大小。

```
function guiSliderPlot.m
function guiSliderPlot
% guiSliderPlot has a slider
% It plots sin(x) from 0 to the value of the slider
% Format: guisliderPlot
f = figure('Visible', 'off', 'Position',...
    [360, 500, 400, 400] );
% Minimum and maximum values for slider
minval = 0;
maxval = 4*pi;
% Create the slider object
slhan = uicontrol('Style','slider','Position',[140,280,100, 50], ...
    'Min', minval, 'Max', maxval,'Callback', @callbackfn);
% Text boxes to show the min and max values and slider value
htmintext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [90, 285, 40,15], 'String', num2str(minval));
htmaxtext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [250, 285, 40,15], 'String', num2str(maxval));
hstext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [170, 340, 40,15], 'Visible', 'off');
% Create axes handle for plot
axhan = axes('Units','Pixels','Position', [100,50,200,200] );
set(f, 'Name', 'Slider Example with sin plot')
movegui(f, 'center')
set([slhan,htmintext,htmaxtext,hstext,axhan], 'Units', 'normalized')
set(f, 'Visible', 'on')
% Call back function displays the current slider value & plots sin
function callbackfn(source,eventdata)
% callbackfn is called by the 'Callback' property
% in the slider
num=get(slhan,'Value');
set(hstext,'Visible','on','String',num2str(num))
x = 0:num/50:num;
y = sin(x);
plot(x,y);
end
end
```

图 14.24 显示了窗口的初始配置，其中包含滑块条、左右两侧显示最小值和最大值的静态文本框，以及位于下方的坐标轴。

滑块条移动后，回调函数会绘制从 0 到滑块条位置的 sin(x)，如图 14.25 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_466_0.png)

图 14.24 坐标轴定位在 GUI 中

