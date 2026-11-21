```
secondnum=str2num(get(htext2,'String')) ;
set(hstext3,'Visible','on',...
    'String',num2str(firstnum * secondnum))
if source == hbutton
    set(hstext3,'ForegroundColor','g')
else
    set(hstext3,'ForegroundColor','r')
end
end
```

GUI functions can also have multiple callback functions. In the example gui-WithTwoPushbuttons, there are two buttons that could be pushed (see Figure 14.22). Each of them has a unique callback function associated with it. If the top button is pushed, its callback function prints red exclamation points (as shown in Figure 14.23). If the bottom button is instead pushed, its callback function prints blue asterisks.

![](bbox=[0.115, 0.513, 0.46, 0.843])

FIGURE 14.22 GUI with two pushbuttons and two callback functions

![](bbox=[0.525, 0.513, 0.87, 0.843])

FIGURE 14.23 The result from the first callback function