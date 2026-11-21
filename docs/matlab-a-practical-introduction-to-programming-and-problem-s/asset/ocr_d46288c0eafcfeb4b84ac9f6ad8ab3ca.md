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

Calling the function brings up the initial configuration shown in Figure 14.19.
Then, when the user interacts by sliding the bar or clicking on an arrow, the cur-
rent value of the slider is shown under it, as shown in Figure 14.20.

# PRACTICE 14.5

Use the Help browser to find the property that controls the increment value on the slider, and modify
the guiSlider function to move in increments of 0.5, regardless of whether an arrow or slider is used.

It is possible to have a callback function invoked, or called, by multiple objects.
For example, the function guiMultiplierf has two editable text boxes for numbers
to be multiplied together, as well as a pushbutton that says “Multiply me!” as
shown in Figure 14.21. Three static text boxes show the ‘x’, ‘=’, and the result

![](bbox=[0.105, 0.685, 0.895, 0.915])

FIGURE 14.19 GUI with slider
FIGURE 14.20 GUI with slider result shown
FIGURE 14.21 Multiplier GUI