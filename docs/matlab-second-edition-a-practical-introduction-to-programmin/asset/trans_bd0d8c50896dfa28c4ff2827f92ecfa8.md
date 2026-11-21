

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_454_0.png)

图 14.14 用户在可编辑文本框中输入的字符串

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_454_1.png)

图 14.15 回调函数的结果

```
guiWithPushbutton.m
function guiWithPushbutton
% guiWithPushbutton has an editable text box and a pushbutton
% Format: guiWithPushbutton or guiWithPushbutton()

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 800, 600] );
hstext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [100, 425, 400, 55] , ...
    'String', 'Enter your string here' );
huiedit = uicontrol('Style', 'edit', 'Position', [100, 400, 400, 40] );
set( f, 'Name', 'GUI with pushbutton' )
movegui( f, 'center' )

% Create a pushbutton that says "Push me!"
hbutton = uicontrol('Style', 'pushbutton', 'String', ...
    'Push me!!', 'Position', [600, 50, 150, 50] , ...
    'Callback', @callbackfn );

% Now the GUI is made visible
set( f, 'Visible', 'on' );

% Call back function
function callbackfn( source, eventdata )
% callbackfn is called by the 'Callback' property
% in the pushbutton
set( [hstext huiedit hbutton], 'Visible', 'off' );
printstr = get( huiedit, 'String' );
hstr = uicontrol('Style', 'text', 'BackgroundColor', ...
    'white', 'Position', [100, 400, 400, 55] , ...
    'String', printstr, ...
    'ForegroundColor', 'Red', 'FontSize', 30 );
set( hstr, 'Visible', 'on' )
end
end
```

在此示例中，用户将字符串输入到编辑框中。但是，按 Enter 键不会触发回调函数；相反，用户必须使用鼠标单击按钮。回调与推按钮对象关联。因此，单击按钮会以较大的红色字体显示该字符串。带有推按钮的初始配置如图 14.16 所示。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_456_0.png)

图 14.16 带有推按钮的 GUI

### 练习 14.4

创建一个将长度从英寸转换为厘米的 GUI。GUI 应包含一个可编辑文本框，用户在其中输入英寸长度，以及一个显示“转换我！”的推按钮。单击按钮会导致 GUI 计算厘米长度并显示结果。实现此功能的回调函数应保持所有对象可见。这意味着用户可以继续转换长度，直到关闭 Figure 窗口。GUI 应显示一个默认长度作为起始值（例如，1 in.）。例如，调用该函数可能会显示图 14.17 所示的 Figure 窗口。

然后，当用户输入长度（例如，5.2 in）并单击按钮时，Figure 窗口将显示新计算的厘米长度（如图 14.18 所示）。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_457_0.png)

图 14.17 带有推按钮的长度转换 GUI

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_457_1.png)

图 14.18 转换 GUI 的结果

另一种可创建的 GUI 对象是滑块。滑块对象具有一个数值，可以通过单击箭头将值上移或下移，或使用鼠标拖动条来控制。默认情况下，数值范围为 0 到 1，但可以使用 'Min' 和 'Max' 属性修改这些值。

函数 guislider 在 Figure 窗口中创建一个最小值为 0、最大值为 5 的滑块。它使用文本框显示最小值和最大值，以及滑块的当前值。

```
guislider.m
function guislider
% guislider is a GUI with a slider

f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 300, 300]);

% Minimum and maximum values for slider
minval = 0;
maxval = 5;

% Create the slider object
slhan = uicontrol('Style', 'slider', 'Position', [80, 170, 100, 50], ...
    'Min', minval, 'Max', maxval, 'Callback', @callbackfn);
% Text boxes to show the minimum and maximum values
hmintext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [40, 175, 30, 30], 'String', num2str(minval));
hmaxtext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [190, 175, 30, 30], 'String', num2str(maxval));
% Text box to show the current value (off for now)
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

调用该函数会显示图 14.19 所示的初始配置。然后，当用户通过拖动条或单击箭头进行交互时，滑块的当前值会在其下方显示，如图 14.20 所示。

### 练习 14.5

使用帮助浏览器查找控制滑块增量值的属性，并修改 guiSlider 函数，使其以 0.5 的增量移动，无论是使用箭头还是滑块。

可以由多个对象调用（或调用）回调函数。例如，函数 guiMultiplierF 有两个可编辑文本框用于输入要相乘的数字，还有一个显示“乘我！”的推按钮，如图 14.21 所示。三个静态文本框显示‘x’、‘=’和乘法的结果

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_458_0.png)

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_458_1.png)

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_458_2.png)

图 14.19 带有滑块的 GUI

图 14.20 显示滑块结果的 GUI

图 14.21 乘法器 GUI

回调函数与推按钮和第二个可编辑文本框都关联。回调函数使用输入参数 source 来确定是哪个对象调用了它；如果由可编辑文本框调用，则以红色显示乘法结果；如果由推按钮调用，则以绿色显示结果。

```
guiMultiplierF.m

function guiMultiplierF
% guiMultiplierF has 2 edit boxes for numbers and
% multiplies them
% Format: guiMultiplierF or guiMultiplierF()

f = figure('Visible', 'off','Color','white','Position',[...
    360, 500, 300, 300]);
firstnum = 0;
secondnum = 0;
product = 0;

huitext = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[120,150,40,40], 'String','X');
hstext2 = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[200,150,40,40], 'String','=');
hstext3 = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[240,150,40,40], 'Visible','off');
huitext = uicontrol('Style','edit','Position',[80,170,40,40],...
    'String',num2str(firstnum));
huitext2 = uicontrol('Style','edit','Position',[160,170,40,40],...
    'String',num2str(secondnum),'Callback',@callbackfn);

set(f,'Name','GUI Multiplier')
movegui(f,'center')

hbutton = uicontrol('Style','pushbutton',...
    'String','Multiply me!',...
    'Position',[100,50,100,50],'Callback',@callbackfn);

set(f,'Visible','on');

function callbackfn(source,eventdata)
% callbackfn is called by the 'Callback' property
% in either the second edit box or the pushbutton

firstnum=str2num(get(huitext,'String'));
```

```
secondnum=str2num(get(huitext2,'String')) ;
set(hstext3,'Visible','on',...
    'String',num2str(firstnum * secondnum))
if source == hbutton
    set(hstext3,'ForegroundColor','g')
else
    set(hstext3,'ForegroundColor','r')
end
end
end
```

GUI 函数也可以有多个回调函数。在示例 guiWithTwoPushbuttons 中，有两个可单击的按钮（见图 14.22）。每个按钮都有一个关联的唯一回调函数。如果单击顶部按钮，其回调函数会打印红色感叹号（如图 14.23 所示）。如果改为单击底部按钮，其回调函数会打印蓝色星号。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_460_0.png)

图 14.22 带有两个推按钮和两个回调函数的 GUI

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_460_1.png)

图 14.23 第一个回调函数的结果

