

- 3. 访问 CMainFrame 类的 PreCreateWindow() 事件，并按如下更改：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if (CFrameWnd::PreCreateWindow(cs) )
        return FALSE;
    // TODO: Modify the Window class or styles here by modifying
    // the CREATESTRUCT cs
    cs.style &= ~FWS_ADDTITLE;
    cs.cx = 420;
    cs.cy = 280;

    return TRUE;
}
```

- 4. 测试应用程序并返回到 MSVC

## 20.3.2 图像列表创建

在 MFC 应用程序中，图像列表基于 **CImageList** 类。该对象的创建分为两个主要步骤，这两个步骤不一定相继进行。一方面，你必须拥有构成列表的图片。另一方面，你必须拥有一个 **CImageList** 变量或指针。

最简单的方法可能是先创建图片。有两种类型：掩码或非掩码。非掩码图像列表设计为图片数组，所有图片具有相同的宽度和高度，但图片不必是正方形。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_657_0.png)

掩码图像列表包含两个宽度和高度相同的图片。与非掩码图像列表不同，掩码图像的两张图片通常表示同一幅插图。第一张图片是彩色的，第二张是单色的。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_657_1.png)

要实际创建图像列表，请声明一个 **CImageList** 变量或指针，并调用其 **Create()** 方法之一进行初始化。它提供了多个版本，如下所示：

```cpp
BOOL Create(int cx, int cy, UINT nFlags, int nInitial, int nGrow);
BOOL Create(UINT nBitmapID, int cx, int nGrow, COLORREF crRefMask);
BOOL Create(LPCTSTR lpszBitmapID, int cx, int nGrow, COLORREF crRefMask);
BOOL Create(CImageList& imagelist1, int nImage1,
            CImageList& imagelist2, int nImage2, int dx, int dy);
CImageList& CImageList::pImageList();
```

此方法的第一个版本允许你描述将要创建的图像列表类型。具体方法是指定每张图片的宽度 (cx)、高度 (cy) 以及创建图像列表类型的标志。nInitial 参数是图像列表将包含的图片数量。_nGrow_ 参数表示图像列表可以增长的图片数量。

如果你使用图像编辑器设计了非掩码位图并想要初始化它，请调用 **Create()** 方法的第二个或第三个版本。_nBitmapID_ 参数是位图的标识符。如果你想提供包含图像标识符的字符串，请将其作为 _lpszBitmapID_ 参数传递。_cx_ 值表示每张图片的宽度。_crMask_ 是用于掩码图片透明度的颜色。与该颜色匹配的图片中的每个像素都将变为黑色。使用此 **Create()** 方法的示例如下：

```cpp
BOOL CAnimationDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    CImageList ImgList;

    ImgList.Create(IDB_IMGLIST, 48, 4, RGB(255, 55, 5));

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

此外，或者不使用 **Create()** 方法，你可以调用 **CImageList::Add()** 将位图添加到 **CImageList** 变量。其语法如下：

```cpp
int Add(CBitmap* pbmImage, CBitmap* pbmMask);
int Add(HICON* pbmImage, COLORREF crMask);
int Add(HICON hIcon );
```

_pbmImage_ 参数表示要添加的位图，除非你想添加图标，在这种情况下你将使用第三个版本。_pbmMask_ 参数是将用于掩码图像列表的位图。你也可以使用颜色，在这种情况下，你将把 COLORREF 值作为第二个参数传递给第二个版本。

如果要从图像列表中删除一张图片，请调用 **CImageList::Remove()** 方法。其语法：

```cpp
BOOL Remove(int nImage);
```

_nImage_ 参数是要删除的图片的索引。与删除图片不同，你可以用另一张图片替换它。这是使用 **CImageList::Replace()** 方法完成的，其语法如下：

```cpp
BOOL Replace(int nImage, CBitmap* pbmImage, CBitmap* pbmMask);
BOOL Replace(int nImage, HICON hIcon);
```

一旦图像列表准备就绪，你可以直接在应用程序中使用它，或将其提供给可以使用它的控件。使用图像列表的一种方法是在对话框、窗体或视图上显示其一张或多张图片。为此，你将调用 **CImageList::Draw()** 方法。其语法是：

```cpp
BOOL Draw(CDC* pdc, int nImage, POINT pt, UINT nStyle);
```

第一个参数 pdc 指定你正在绘制的设备上下文。nImage 参数是你要绘制的图片的索引。pt 参数是一个 POINT 或 CPoint 值，指定新图片的位置。nStyle 参数是一个标志，指定图片将如何绘制。

### 实践学习：使用图像列表

- 1. 从随本书附带的 AirCraft 文件夹中导入以下位图，并按如下更改它们的 ID：

| 文件 | ID |
|---|---|
| AH64.bmp | IDB_AH64 |
| AH64SIDE.bmp | IDB_AH64SIDE |
| AK1OWA.bmp | IDB_AK1OWA |
| COMANCHE.bmp | IDB_COMANCHE |

- 2. 在视图类的头文件中，声明一个名为 ImgList 的私有 CImageList 变量

- 3. 在视图类的头文件中，声明另一个名为 nImage 的私有 int 变量

- 4. 在视图类的构造函数中，按如下方式初始化图像列表和 nImage 变量：

```cpp
CAirCraftView::CAirCraftView()
{
    // TODO: add construction code here
    ImgList.Create(400, 180, ILC_COLOR, 4, 1);

    CBitmap Bmp[4];

    Bmp[0].LoadBitmap(IDB_AH64);
    ImgList.Add(&Bmp[0], RGB(0, 0, 0));
    Bmp[1].LoadBitmap(IDB_AH64SIDE);
    ImgList.Add(&Bmp[1], RGB(0, 0, 0));
    Bmp[2].LoadBitmap(IDB_AK1OWA);
    ImgList.Add(&Bmp[2], RGB(0, 0, 0));
    Bmp[3].LoadBitmap(IDB_COMANCHE);
    ImgList.Add(&Bmp[3], RGB(0, 0, 0));

    nImage = 0;
}
```

- 5. 在视图类的 OnPaint() 事件中，通过调用 CImageList::Draw() 方法显示图像，如下所示：

```cpp
void CAirCraftView::OnDraw(CDC* pDC)
{
    CAirCraftDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    ImgList.Draw(pDC, nImage, CPoint(255, 255), ILD_NORMAL);
    // TODO: add draw code for native data here
}
```

- 6. 打开 IDR_MAINFRAME 菜单。在 View 菜单的 Status Bar 菜单项下，添加一个分隔符，然后添加一个标题为 &AH64 的新菜单项，并按 Enter

- 7. 右键单击新菜单项，然后单击 Add Event Handler...

- 8. 将消息类型接受为 COMMAND。在类列表中，单击 CAirCraftView。接受函数名。然后单击 Add And Edit，并按如下方式实现事件：

```cpp
void CAirCraftView::OnViewAh64()
{
    // TODO: Add your command handler code here
    nImage = 0;
    Invalidate();
}
```

- 9. 同样，在 View 菜单下，创建一个标题为 &AH64 Side 的新菜单项，并按 Enter

- 10. 为新菜单项添加 COMMAND 事件处理程序。将其与视图类关联，并按如下方式实现：

```cpp
void CAirCraftView::OnViewAh64side()
{
    // TODO: Add your command handler code here
    nImage = 1;
    Invalidate();
}
```

- 11. 同样，在 View 菜单下，创建一个标题为 &kiowa 的新菜单项，并按 Enter

- 12. 为新菜单项添加 COMMAND 事件处理程序。将其与视图类关联，并按如下方式实现：

```cpp
void CAirCraftView::OnViewAkiowa()
{
    // TODO: Add your command handler code here
    nImage = 2;
    Invalidate();
}
```

- 13. 同样，在 View 菜单下，创建一个标题为 &Commanche 的新菜单项，并按 Enter

- 14. 为新菜单项添加 COMMAND 事件处理程序。将其与视图类关联，并按如下方式实现：

```cpp
void CAirCraftView::OnViewCommanche()
{
    // TODO: Add your command handler code here
    nImage = 3;
    Invalidate();
}
```

- 15. 测试应用程序

