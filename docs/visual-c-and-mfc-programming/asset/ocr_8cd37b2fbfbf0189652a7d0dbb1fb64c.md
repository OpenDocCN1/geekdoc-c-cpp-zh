```
cs.style |= WS_VSCROLL | WS_HSCROLL;
return CView::PreCreateWindow(cs);
}
```

![](bbox=[0.37, 0.16, 0.74, 0.38])

If you are creating a dialog box and you want to equip it with a vertical scroll bar, at design time, set its Vertical Scroll property to True:

![](bbox=[0.38, 0.44, 0.73, 0.6])

To equip the dialog box with only a horizontal scroll bar, set its Horizontal Scroll property to True. In the same way, to provide both scroll bars to a dialog box, set both properties to True:

![](bbox=[0.3, 0.68, 0.81, 0.83])