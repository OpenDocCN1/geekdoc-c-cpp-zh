```
{
    case 1:
        color=RGB(10*(i-1),10*(i-1),10*(i-1));
        break;//bw monotone
    case 2:
        color=RGB(10*(i-1),0,0); break; //red
        monotone
    case 3:
        color=RGB(0,10*(i-1),0); break; //green
        monotone
    case 4:
        color=RGB(0,0,10*(i-1)); break; //blue
        monotone
    case 5:
        color=RGB(10*(i-1),10*(i-1),0); break; //
        yellow monotone
    }
    home=CPoint(650+(width+10)*(j-1),50+(height+5)*(i-1));
    rt=CRect(CPoint(home),CSize(width,height));
    dc.FillSolidRect(rt,color);
}
}
```

# ## 2.5 Event and Event Handler

In object-oriented programming, an *event* is defined as an interrupt or a happening during runtime that requires immediate attention and response. The response to an event is the *event handler*, which is a function. An event can be regarded as an interrupt where a call to a specific task in the computer is immediately performed. Some obvious examples of events are the left click of the mouse, a key stroke, a choice of an item in a menu, and a push-button click. Table 2.3 lists some of the most common events in Windows. Of particular interest is ON_WM_PAINT(), which triggers the initial display of the application in the main window using a default function called OnPaint(). The display is also updated through an

| Event | Description | Event Handler |
| :--- | :--- | :--- |
| ON_WM_PAINT() | Display in main window | OnPaint() |
| ON_WM_LBUTTONDOWN() | Mouse's left click | OnLButtonDown() |
| ON_WM_LBUTTONDBLCLK() | Mouse's double left click | OnLButtonDblClk() |
| ON_WM_LBUTTONUP() | Mouse's left button release | OnLButtonUp() |
| ON_WM_RBUTTONDOWN() | Mouse's right click | OnRButtonDown() |
| ON_WM_MOUSEMOVE() | Mouse move | OnMouseMove() |
| ON_WM_KEYDOWN() | Key press on the keyboard | OnKeyDown() |
| ON_BN_CLICKED() | Click on CButton object | to be named by the user |
| ON_COMMAND() | Menu item activation | to be named by the user |