

## DrawText() 函数

此函数用于在指定矩形内写入字符串。其一般声明如下：

```
int DrawText(HDC hdc,
LPCTSTR lpchStringValue,
int nStringSize,
LPRECT lpTargetRectangle,
UINT uStringFormat);
```

DrawText() 函数接受五个参数，如 hDc、lpchStringValue、nStringSize、lpTargetRectangle 和 uStringFormat。第一个参数 hDc 是设备上下文的句柄。第二个参数 lpchStringValue 是指向我们要在矩形内写入的常量字符串的指针。第三个参数 nStringSize 是一个整数变量，指示我们要在矩形内写入的字符串值的大小。如果 nStringSize 参数的值为 -1，则字符串值必须是以 null 结尾的。第四个参数 lpTargetRectangle 是指向包含我们要在其中写入字符串的矩形的 RECT 结构体的长指针。第五个参数 uStringFormat 是一个无符号整数变量，指示我们要在矩形内写入的字符串的格式或对齐方式。有多种已定义的格式用于对齐目标矩形内的字符串值。以下是不同字符串格式的列表。uStringFormat 参数采用以下字符串格式常量值之一，并将目标字符串值对齐到矩形内：

| 格式常量值 | 描述 |
|---|---|
| DT_BOTTOM | 该文本格式的常量值用于将字符串对齐到目标矩形的底部 |
| DT_CENTER | 该文本格式的常量值用于将字符串水平对齐到目标矩形的中心 |
| DT_LEFT | 该文本格式的常量值用于将字符串对齐到目标矩形的左侧 |
| DT_RIGHT | 该文本格式的常量值用于将字符串对齐到目标矩形的右侧 |
| DT_SINGLELINE | 该文本格式的常量值用于将字符串对齐到单行 |
| DT_TOP | 该文本格式的常量值用于将字符串对齐到目标矩形的顶部位置 |
| DT_VCENTER | 该文本格式的常量值用于将字符串垂直对齐到目标矩形的中心 |

## RECT 结构体

RECT 结构体定义一个矩形。以下是 RECT 结构体的一般声明：

```
typedef struct RECT
{
    LONG Initial-Horizontal;
    LONG Initial-Vertical;
    LONG Final-Horizontal;
    LONG Final-Vertical;
} RECT, *PRECT;
```

RECT 结构体有四个成员或属性，如 Initial-Horizontal、Initial-Vertical、Final-Horizontal 和 Final-Vertical。RECT 结构体的所有四个属性或成员都是长整型变量。第一个和第二个参数 Initial-Horizontal 和 Initial-Vertical 分别指示矩形的初始 x 坐标和初始 y 坐标，它们构成矩形的左上角。第三个和第四个参数 Final-Horizontal 和 Final-Vertical 分别指示矩形的最终 x 坐标和最终 y 坐标，它们构成矩形的右下角。

## SetBkColor() 函数

此函数用于使用其参数指定的颜色设置文本的背景颜色。其一般声明如下：

```
COLORREF SetBkColor(HDC hDc, COLORREF crRGBColorReference);
```

此函数接受两个参数。这些参数是 hDc 和 crRGBColorReference。第一个参数 hDc 是设备上下文的句柄。第二个参数 crRGBColorReference 指示我们要用于背景颜色的指定颜色值的引用。该参数采用 RGB 宏来为背景设置指定颜色。当 RGB 宏为背景设置指定颜色时，它返回 COLORREF，指示由 RGB 宏设置的指定颜色的引用。当 SetBkColor() 函数成功执行时，它返回由 RGB 宏设置的指定颜色的引用。

## SetTextColor() 函数

此函数用于使用指定颜色为指定设备上下文设置文本颜色。其一般声明如下：

```
COLORREF SetTextColor(HDC hDc, COLORREF crRGBColorReference);
```

此函数接受两个参数，如 hDc 和 crRGBColorReference。第一个参数 hDc 是我们要为其设置文本颜色的设备上下文的句柄。第二个参数 crRGBColorReference 是 RGB 宏的颜色引用。该参数采用 RGB 宏，通过组合红色、绿色和蓝色颜色的三个整数值来设置指定颜色。当 RGB 宏从红色、绿色和蓝色颜色的整数值组合中创建新颜色时，它返回对新创建颜色的引用。RGB 宏创建的新颜色被赋值给 COLORREF。当此函数成功执行时，它以 COLORREF 形式返回为指定设备上下文创建的新颜色的引用，否则，此函数返回 NULL。

## GetDC() 函数

此函数用于获取指定窗口客户区的设备上下文句柄。设备上下文在 GDI 函数中用于在指定窗口的客户区绘制图形。以下是 GetDC 函数的一般声明：

```
HDC GetDC(HWND hWnd);
```

此函数接受一个参数 hWindow，指示我们要为其获取设备上下文的窗口的句柄。如果我们要获取指定窗口客户区的设备上下文，则将该指定窗口的句柄传递给 GetDC() 函数的参数。当此函数成功执行时，它返回指定窗口客户区的设备上下文句柄，否则，此函数返回 NULL 值。

## GetClientRect() 函数

此函数用于获取指定窗口客户区的坐标。此函数获取指定窗口的完整矩形客户区，该区域指定了指定窗口客户区的左上角和右下角。窗口的客户区不包括窗口的边框。以下是 GetClientRect() 函数的一般声明：

```
BOOL GetClientRect(HWND hWnd, LPRECT lpRectStructure);
```

此函数接受两个参数，如 hWindow 和 lpRectStructure。第一个参数 hWindow 是指定窗口的句柄，其客户坐标将被检索。第二个参数 lpRectStructure 是指向 RECT 结构体的长指针，用于获取指定窗口的客户坐标。该参数获取指定窗口的客户坐标，即初始水平、初始垂直以及最终水平和最终垂直坐标，并用指定窗口的客户坐标填充 RECT 结构体。当 GetClientRect() 函数成功执行时，它返回 true 或非零值，否则，它返回 false 或零。

## MoveToEx() 函数

此函数用于将光标从应用程序窗口的当前位置移动到指定位置。当我们要在应用程序窗口的指定位置或位置上绘图时，通常使用此函数。当我们要在应用程序窗口的指定位置上绘图时，首先使用此函数将光标移动到该指定位置，然后在应用程序窗口的该指定位置上绘图。其一般声明如下：

```
BOOL MoveToEx(HDC hDc, int Target_XPos, int Target_YPos,
LPPOINT lpPoint);
```

此函数接受四个参数，如 hDc、Target_XPos、Target_YPos 和 lpPoint。第一个参数 hDc 是设备上下文的句柄。第二个参数 Target_XPos 是我们要移动到的光标的指定 x 坐标或初始水平位置。第三个参数 Target_YPos 是我们要移动到的光标的指定 y 坐标或初始垂直位置。第四个参数 lpPoint 是指向 POINT 结构体的长指针，用于接收光标的先前水平和垂直位置。如果将 lpPoint 参数设置为 NULL，则 MoveToEx() 函数不检索光标的先前水平和垂直位置。MoveToEx() 函数返回一个布尔值，即 true（非零值）或 false（零）。当此函数成功执行时，它返回非零值或 true，否则，此函数返回零或 false。

