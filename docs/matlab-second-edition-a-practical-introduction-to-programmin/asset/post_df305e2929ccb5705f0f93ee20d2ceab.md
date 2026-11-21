
![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_454_0.png)

FIGURE 14.14 String entered by user in editable text box

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_454_1.png)

FIGURE 14.15 Result from the callback function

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

In this case, the user types the string into the edit box. Hitting Enter, however, does not cause the callback function to be called; instead, the user must push the button with the mouse. The callback is associated with the pushbutton object. So, pushing the button will bring up the string in a larger red font. The initial configuration with the pushbutton is shown in Figure 14.16.

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_456_0.png)

FIGURE 14.16 GUI with a pushbutton

### PRACTICE 14.4

Create a GUI that will convert a length from inches to centimeters. The GUI should have an editable text box in which the user enters a length in inches, and a pushbutton that says “Convert me!” Pushing the button causes the GUI to calculate the length in centimeters and display that. The callback function that accomplishes this should leave all objects visible. That means that the user can continue converting lengths until the Figure Window is closed. The GUI should display a default length to begin with (e.g., 1 in.). For example, calling the function might bring up the Figure Window shown in Figure 14.17.

Then, when the user enters a length (e.g., 5.2 in) and pushes the button, the Figure Window will show the new calculated length in centimeters (as seen in Figure 14.18).

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_457_0.png)

FIGURE 14.17 Length conversion GUI with pushbutton

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_457_1.png)

FIGURE 14.18 Result from conversion GUI

Another GUI object that can be created is a slider. The slider object has a numerical value, and can be controlled by either clicking on the arrows to move the value up or down, or by sliding the bar with the mouse. By default the numerical value ranges from 0 to 1, but these values can be modified using the 'Min' and 'Max' properties.

The function guislider creates in a Figure Window a slider that has a minimum value of 0 and a maximum value of 5. It uses text boxes to show the minimum and maximum values, and also the current value of the slider.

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

Calling the function brings up the initial configuration shown in Figure 14.19. Then, when the user interacts by sliding the bar or clicking on an arrow, the current value of the slider is shown under it, as shown in Figure 14.20.

### PRACTICE 14.5

Use the Help browser to find the property that controls the increment value on the slider, and modify the guiSlider function to move in increments of 0.5, regardless of whether an arrow or slider is used.

It is possible to have a callback function invoked, or called, by multiple objects. For example, the function guiMultiplierF has two editable text boxes for numbers to be multiplied together, as well as a pushbutton that says “Multiply me!” as shown in Figure 14.21. Three static text boxes show the ‘x’, ‘=’, and the result

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_458_0.png)

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_458_1.png)

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_458_2.png)

FIGURE 14.19 GUI with slider

FIGURE 14.20 GUI with slider result shown

FIGURE 14.21 Multiplier GUI

of the multiplication. The callback function is associated with both the pushbutton and the second editable text box. The callback function uses the input argument source to determine which object called it; it displays the result of the multiplication in red if called by the editable text box, or it displays the result in green if called by the pushbutton.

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

GUI functions can also have multiple callback functions. In the example guiWithTwoPushbuttons, there are two buttons that could be pushed (see Figure 14.22). Each of them has a unique callback function associated with it. If the top button is pushed, its callback function prints red exclamation points (as shown in Figure 14.23). If the bottom button is instead pushed, its callback function prints blue asterisks.

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_460_0.png)

FIGURE 14.22 GUI with two pushbuttons and two callback functions

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_460_1.png)

FIGURE 14.23 The result from the first callback function
