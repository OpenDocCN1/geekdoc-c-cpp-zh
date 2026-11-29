

```
pDC->SelectObject(pnOld);
pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_244_0.png)

要控制自己的单位系统、坐标轴方向或应用程序转换应用程序中使用的单位的方式，请使用 MM_ISOTROPIC 或 MM_ANISOTROPIC 映射模式之一。首先要做的是调用 CDC::SetMapMode() 成员函数并指定这两个常数之一（MM_ISOTROPIC 或 MM_ANISOTROPIC）。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetMapMode(MM_ISOTROPIC);
    pDC->SetViewportOrg(220, 150);

    // Draw a square with a red border and an aqua background
    pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_245_0.png)

不应依赖上图。在以 MM_ISOTROPIC（或 MM_ANISOTROPIC）作为参数调用 CDC::SetMapMode() 函数后，不应止步于此：这两种映射模式的目的是让你控制坐标轴的方向和单位的转换。

两种映射模式的区别在于，使用 MM_ISOTROPIC 映射模式时，水平轴上的一个单位等同于垂直轴上的一个单位。MM_ANISOTROPIC 映射模式并非如此，它允许你控制每个轴上单位应如何转换。

因此，在调用 SetMapMode() 并指定 MM_ISOTROPIC（或 MM_ANISOTROPIC）后，必须调用 CDC::SetWindowExt() 成员函数。此方法指定每个新单位将由旧单位系统或默认单位系统乘以多少。CDC::SetWindowExtEx() 成员函数有两个版本，语法如下：

```
CSize SetWindowExt(int cx, int cy);
CSize SetWindowExtEx(SIZE size);
```

如果使用第一个版本，此函数的第一个参数 cx 指定水平轴上每个单位使用的逻辑转换乘数。第二个参数 cy 指定垂直轴上每个单位使用的逻辑转换乘数。

如果已知所需的逻辑宽度和高度（作为 SIZE 结构），可以使用该方法的第二个版本。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetMapMode(MM_ISOTROPIC);
    pDC->SetViewportOrg(220, 150);
    pDC->SetWindowExt(640, 640);

    // Draw a square with a red border and an aqua background
    pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_246_0.png)

调用 SetWindowExt() 成员函数后，应调用 SetViewportExt() 方法。其作用是指定所使用设备上下文的水平和垂直单位。它有两个版本，语法如下：

```
CSize SetViewportExt(int cx, int cy);
CSize SetViewportExt(SIZE size);
```

要使用此函数的第一个版本，必须将设备转换单位作为水平轴的 cx 和垂直轴的 cy 提供。

如果已知设备单位转换的宽度/高度组合大小，可以使用该函数的第二个版本并提供此 size 参数。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetMapMode(MM_ISOTROPIC);
    pDC->SetViewportOrg(220, 150);
    pDC->SetWindowExt(640, 640);
    pDC->SetViewportExt(480, -480);

    // Draw a square with a red border and an aqua background
    // pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_247_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_248_0.png)

## 第 9 章：字符串

- 字符串基础
- 字符串操作
- 字符串的字符
- CString 类
- 处理单个字符
- 子字符串

### 9.1 字符串基础

#### 9.1.1 以空字符结尾的字符串

字符串是一组可打印的字母或符号。符号可以作为单个字符使用，或者多个符号可以组合成一个单词或句子。符号在计算机内存中以连续方式排列，因此最后一个符号是空字符。示例如下：

| M | a | t | h | e | m | a | t | i | c | s | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|

这样的值称为以空字符结尾的字符串，因为最后一个符号是空终止字符 "\0"。为这种字符串分配空间时，必须提供的空间为其字符数 + 1。

与大多数其他变量一样，要使用字符串，可以先声明一个用于保存它的变量。要声明字符串变量，可以使用 **char** 数据类型并创建一个符号数组。以下是两个示例：

```
char StrName[20];
char *Sentence;
```

初始化这些变量之一的最简单方法是在声明变量时为其赋值。初始化后，此类变量可以用于任何可以利用它的函数中。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    char *StrName = "Euzhan Palcy";
    pDC->TextOut(20, 22, StrName, 12);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_249_0.png)

初始化字符串变量后，变量所持有的字符串称为其值。在上面的示例中，Euzhan Palcy 是 StrName 变量的字符串值，或者简单地说是其值。

编写 Microsoft Windows 应用程序时，也可以使用 **CHAR** 数据类型声明字符串。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CHAR *StrName = "Euzhan Palcy";

    pDC->TextOut(20, 22, StrName, 12);
}
```

如果面向国际受众并在应用程序中涉及 Unicode，可以使用 **TCHAR** 数据类型声明字符串：

```
void CExoView::OnDraw(CDC* pDC)
{
    TCHAR *StrName = "Euzhan Palcy";

    pDC->TextOut(20, 22, StrName, 12);
}
```

或者，可以使用 **_TCHAR_** 声明此类变量。通常，要为国际受众初始化以空字符结尾的字符串变量，应使用 **_T_**、**TEXT** 或 **_TEXT_** 宏。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    char *StrName = _T("Euzhan Palcy");

    pDC->TextOut(20, 22, StrName, 12);
}
```

也可以用跨多行的值初始化字符串变量。为此，在创建字符串时，每行以双引号结尾，下一行以另一组双引号开头。示例如下：

```
void CExerciseDlg::OnMsgBox()
{
    // TODO: Add your control notification handler code here
    char Sentence[] = "The name you entered is not in our records.\n"
                    "If you think there is a mistake, please contact HR.\n"
                    "You can also send an email to humainres@functionx.com";

    MessageBox(Sentence);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_250_0.png)

#### 9.1.2 标准 string 类

标准模板库 (STL) 提供了一个可用于字符串操作的类。此类称为 **basic_string**，并被类型定义为 **string**。要使用

