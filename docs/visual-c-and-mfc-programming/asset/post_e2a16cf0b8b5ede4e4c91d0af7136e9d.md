
```
pDC->SelectObject(pnOld);
pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_244_0.png)

To control your own unit system, the orientation of the axes or how the application converts the units used on your application, use either the MM_ISOTROPIC or the MM_ANISOTROPIC mapping modes. The first thing you should do is to call the CDC::SetMapMode() member function and specify one of these two constants (either MM_ISOTROPIC or MM_ANISOTROPIC). Here is an example:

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

You should not rely on the above picture. After calling the CDC::SetMapMode() function with MM_ISOTROPIC (or MM_ANISOTROPIC) as argument, you are not supposed to stop there: The purpose of these two map modes is to let you control the orientation of the axes and the conversion of the units.

The difference between both mapping modes is that, when using the MM_ISOTROPIC map mode, one unit in the horizontal axis is equivalent to one unit in the vertical axis. This is not the case for the MM_ANISOTROPIC map mode which allows you to control however the units should be converted on each individual axis.

Therefore, after calling SetMapMode() and specifying the MM_ISOTROPIC (or MM_ANISOTROPIC), you must call the CDC::SetWindowExt() member function. This method specifies how much each new unit will be multiplied by the old or default unit system. The CDC::SetWindowExtEx() member function comes in two versions with the following syntaxes:

```
CSize SetWindowExt(int cx, int cy);
CSize SetWindowExtEx(SIZE size);
```

If using the first version, the first argument to this function, cx, specifies the logical conversion multiplier used for each unit on the horizontal axis. The second argument, cy, specifies the logical conversion multiplier used for each unit on the vertical axis.

The second version of the method can be used if you know the desired logical width and height as a SIZE structure. Here is an example:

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

After calling the SetWindowExt() member function, you should call the SetViewportExt() method. Its job is to specify the horizontal and vertical units of the device context being used. It comes in two versions with the following syntaxes:

```
CSize SetViewportExt(int cx, int cy);
CSize SetViewportExt(SIZE size);
```

To use the first version of this function, you must provide the units of device conversion as cx for the horizontal axis and as cy for the vertical axis.

If you know the size as a width/height combination of the device unit conversion, you can use the second version of the function and supply this size argument.

Here is an example:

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

## Chapter 9: Strings

- Fundamentals of Strings
- Operations on Strings
- Characters of a String
- The CString Class
- Working with Individual Characters
- Sub Strings

### 9.1 Fundamentals of Strings

#### 9.1.1 Null-Terminated Strings

A string is a group of printable letters or symbols. The symbol can be used as a single character or some symbols can be combined to produce a word or a sentence. The symbols are aligned in the computer memory in a consecutive manner so the last symbol is the null character. Here is an example:

| M | a | t | h | e | m | a | t | i | c | s | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|

Such a value is called a null-terminated string because the last symbol is the null-terminated character "\0". When allocating space for such a string, the space must be provided as the number of its characters + 1.

Like most other variables, to use a string, you can first declare a variable that would hold it. To declare a string variable, you can use the **char** data type and create an array of symbols. Here are two examples:

```
char StrName[20];
char *Sentence;
```

The easiest way to initialize one of these variables is to give it a value when the variable is declared. Once it has been initialized, such a variable can be used in any function that can take advantage of it. Here is an example:

```
void CExoView::OnDraw(CDC* pDC)
{
    char *StrName = "Euzhan Palcy";
    pDC->TextOut(20, 22, StrName, 12);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_249_0.png)

When a string variable has been initialized, the string the variable holds is called its value. In the example above, Euzhan Palcy is the string value, or simply the value, of the StrName variable.

When writing applications for Microsoft Windows, you can also declare a string using the **CHAR** data type. Here is an example:

```
void CExoView::OnDraw(CDC* pDC)
{
    CHAR *StrName = "Euzhan Palcy";

    pDC->TextOut(20, 22, StrName, 12);
}
```

If you are writing for an international audience and involve unicode in your application, you can declare the string using the **TCHAR** data type:

```
void CExoView::OnDraw(CDC* pDC)
{
    TCHAR *StrName = "Euzhan Palcy";

    pDC->TextOut(20, 22, StrName, 12);
}
```

Alternatively, you can use **_TCHAR_** to declare such a variable. Normally, to initialize a null-terminated string variable for an international audience, you should use the **_T_**, the **TEXT** or the **_TEXT_** macros. Here is an example:

```
void CExoView::OnDraw(CDC* pDC)
{
    char *StrName = _T("Euzhan Palcy");

    pDC->TextOut(20, 22, StrName, 12);
}
```

You can also initialize a string variable with a value that spans various lines. To do this, when creating the string, end each line with a double-quote and start the other with another double-quotes. Here is an example:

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

#### 9.1.2 The Standard string Class

The Standard Template Library (STL) provides a class that can be used for string manipulation. This class is called **basic_string** and it was type-defined as **string**. To use
