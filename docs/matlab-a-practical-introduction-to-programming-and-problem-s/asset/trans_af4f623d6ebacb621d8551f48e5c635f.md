

如图 14.13 所示的 Figure 窗口将出现在屏幕中央。静态文本框无需与用户交互。

在下一个示例中，我们将允许用户在可编辑文本框中输入字符串，然后 GUI 会以红色显示用户的字符串。在本示例中，将有用户交互。首先用户必须输入一个字符串，一旦发生这种情况，用户在可编辑文本框中的输入将不再显示，而是用户输入的字符串将以较大的红色字体显示在静态文本框中。当用户的操作（称为 *事件*）引起响应时，会发生的是调用（或触发）一个 *回调函数*。这是 GUI 函数中的一个 *嵌套函数*。本示例的算法如下：

- 创建 Figure 窗口，但将其设为不可见。
- 将 Figure 的颜色设为白色，添加标题，并将其移至屏幕中心。
- 创建一个带有输入字符串说明的静态文本框。
- 创建一个可编辑文本框。
  - 其样式为 'edit'。
  - 必须指定回调函数，因为用户输入字符串需要响应（使用嵌套函数的函数句柄）。
- 使 GUI 可见，以便用户可以看到说明并输入字符串。
- 输入字符串时，将调用回调函数 *callbackfn*。请注意，在函数标题中，有两个输入参数，*source* 和 *eventdata*。输入参数 *source* 指的是调用它的 *uicontrol* 对象的句柄；*eventdata* 可以在结构体中存储用户执行操作的信息（例如，按键）。
- 嵌套函数 *callbackfn* 的算法如下：
  - 将之前的 GUI 对象设为不可见。
  - 获取用户输入的字符串。（注：可以使用 *source* 或函数句柄名称 *htext* 来引用输入字符串的对象。）
  - 创建一个静态文本框，以较大字体以红色打印字符串。
  - 使这个新对象可见。

![](img/bc8d48fdf2085fada03ec857f02d9145_455_0.png)

## 图 14.13 带有静态文本框的简单 GUI

```
guiWithEditbox.m
function guiWithEditbox
% guiWithEditbox has an editable text box
% and a callback function that prints the user's
% string in red
% Format: guiWithEditbox or guiWithEditbox()

% Create the GUI but make it invisible for now
f = figure ('Visible', 'off','Color','white','Position',...
    [360, 500, 800, 600] );
% Put a name on it and move it to the center of the screen
set(f, 'Name', 'GUI with editable text')
movegui (f,'center')

% Create two objects: a box where the user can type and
% edit a string and also a text title for the edit box
hstext = uicontrol ('Style','text',...
    'BackgroundColor', 'white',...
    'Position',[100,425,400, 55] ...
    'String', 'Enter your string here');
huitext = uicontrol ('Style','edit',...
    'Position',[100, 400, 400, 40] ...
    'Callback','@callbackfn');

% Now the GUI is made visible
set (f, 'Visible', 'on');

% Call back function
function callbackfn(source,eventdata)
    % callbackfn is called by the 'Callback' property
    % in the editable text box
    set ([hstext huitext],'Visible','off');
    % Get the string that the user entered and print
    % it in big red letters
    printstr = get (huitext,'String');
    hstr = uicontrol ('Style','text',...
        'BackgroundColor', 'white',...
        'Position',[100,400,400,55] ...
        'String',printstr,...
        'ForegroundColor','Red','FontSize',30 );
    set (hstr,'Visible','on')
end
end
```

首次使 Figure 窗口可见时，将显示静态文本和可编辑文本框。在此示例中，用户输入了“hi and how are you？”请注意，要输入字符串，用户必须先在可编辑文本框中单击鼠标。用户输入的字符串如图 14.14 所示。

用户输入字符串并按下 Enter 键后，将执行回调函数；结果如图 14.15 所示。

现在，我们将向 GUI 添加一个推按钮。这次，用户将输入一个字符串，但回调函数将在推按钮被按下时调用。

![](img/bc8d48fdf2085fada03ec857f02d9145_457_0.png)

## 图 14.14 用户在可编辑文本框中输入的字符串

![](img/bc8d48fdf2085fada03ec857f02d9145_457_1.png)

## 图 14.15 回调函数的结果

```
guiWithPushbutton.m
function guiWithPushbutton
% guiWithPushbutton has an editable text box and a pushbutton
% Format: guiWithPushbutton or guiWithPushbutton()

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 800, 600] )
hstext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [100, 425, 400, 55] , ...
    'String', 'Enter your string here' );
huitext = uicontrol('Style', 'edit', 'Position', [100, 400, 400, 40] );
set( f, 'Name', 'GUI with pushbutton' )
movegui( f, 'center' )

% Create a pushbutton that says "Push me!"
hbutton = uicontrol( 'Style', 'pushbutton', 'String', ...
    'Push me!!', 'Position', [600, 50, 150, 50] , ...
    'Callback', @callbackfn );

% Now the GUI is made visible
set( f, 'Visible', 'on' );

% Call back function
function callbackfn( source, eventdata )
% callbackfn is called by the 'Callback' property
% in the pushbutton
set( [hstext huitext hbutton], 'Visible', 'off' );
printstr = get( huitext, 'String' );
hstr = uicontrol( 'Style', 'text', 'BackgroundColor', ...
    'white', 'Position', [100, 400, 400, 55] , ...
    'String', printstr, ...
    'ForegroundColor', 'Red', 'FontSize', 30 );
set( hstr, 'Visible', 'on' )
end
end
```

在此示例中，用户将字符串输入到编辑框中。但是，按下 Enter 键不会导致调用回调函数；相反，用户必须用鼠标单击按钮。回调与推按钮对象关联。因此，单击按钮将以较大的红色字体显示字符串。带有推按钮的初始配置如图 14.16 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_459_0.png)

## 图 14.16 带有推按钮的 GUI

## 练习 14.4

创建一个可将长度从英寸转换为厘米的 GUI。GUI 应包含一个可编辑文本框，用户在其中输入英寸长度，以及一个显示 'Convert me!' 的推按钮。单击按钮会导致 GUI 计算厘米长度并显示结果。实现此功能的回调函数应保持所有对象可见。这意味着用户可以继续转换长度，直到关闭 Figure 窗口。GUI 应最初显示一个默认长度（例如，1 英寸）。例如，调用该函数可能会显示图 14.17 所示的 Figure 窗口。

然后，当用户输入长度（例如，5.2 英寸）并单击按钮时，Figure 窗口将显示新计算的厘米长度（如图 14.18 所示）。

![](img/bc8d48fdf2085fada03ec857f02d9145_460_0.png)

## 图 14.17 带有推按钮的长度转换 GUI

![](img/bc8d48fdf2085fada03ec857f02d9145_460_1.png)

## 图 14.18 转换 GUI 的结果

另一种可创建的 GUI 对象是滑块。滑块对象具有一个数值，可以通过单击箭头将值上移或下移，或用鼠标拖动条来控制。默认情况下，数值范围为 0 到 1，但可以使用 'Min' 和 'Max' 属性修改这些值。

函数 guislider 在 Figure 窗口中创建一个滑块，其最小值为 0，最大值为 5。它使用文本框显示最小值和最大值，以及滑块的当前值。

```
guislider.m
function guislider
% guislider is a GUI with a slider

f = figure('Visible', 'off','Color','white','Position',...
   [360, 500, 300, 300]);

% Minimum and maximum values for slider
minval = 0;
maxval = 5;

% Create the slider object
slhan = uicontrol('Style','slider','Position',[80,170,100, 50], ...
   'Min', minval, 'Max', maxval,'Callback', @callbackfn);

% Text boxes to show the minimum and maximum values
hmintext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
   'Position', [40, 175, 30, 30], 'String', num2str(minval));
hmaxtext = uicontrol('Style', 'text', 'BackgroundColor', 'white',...
   'Position', [190, 175, 30,30], 'String', num2str(maxval));

% Text box to show the current value (off for now)
```

