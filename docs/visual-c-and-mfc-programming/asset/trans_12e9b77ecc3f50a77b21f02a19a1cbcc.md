

| IDC_YEAR | int | m_Year | | |
| IDC_DOORS | int | m_Doors | | |
| IDC_MILEAGE | long | m_Mileage | | |
| IDC_TRANSMISSION | int | m_Transmission | | |
| IDC_AC | BOOL | m_AC | | |
| IDC_AIR_BAGS | BOOL | m_AirBags | | |
| IDC_CRUISE_CONTROL | BOOL | m_CruiseControl | | |
| IDC_CONVERTIBLE | BOOL | m_Convertible | | |
| IDC_CASSETTE | BOOL | m_Cassette | | |
| IDC_CD_PLAYER | BOOL | m_CDPlayer | | |
| IDC_PICTURE | BOOL | m_Picture | CStatic | m_Picture |

- 7. 保存所有

## 21.1.4 树控件消息

树控件的大多数消息都是通知消息，发送给其父窗口。例如，`NM_CLICK` 消息发送到充当父窗口的对话框或窗体，表示已单击树控件。如果单击是使用右键完成的，则改为发送 `NM_RCLICK` 消息。同样，如果用户双击控件，则发送 `NM_DBLCLK` 消息。如果用户使用右键双击，则发送 `NM_DBCLCLK` 消息。

如前所述，用户有能力展开至少有一个子项的节点。当用户发起会展开节点的操作时，树控件会发送 `TVN_ITEMEXPANDING`。在项展开后，控件会发送 `TVN_ITEMEXPANDED` 消息。

### 实践学习：使用树控件消息

- 1. 在对话框上，右键单击树控件，然后单击“添加事件处理程序”...
- 2. 在“消息类型”列表框中，单击 `TVN_SELCHANGED`。在“类列表”中，确保选中了 CCarInventory2Dlg
- 3. 在“函数处理程序名”中，将名称更改为 `OnCarSelectedChange`，然后单击“添加并编辑”
- 4. 按如下方式实现 OnPaint 和 OnCarSelectedChange 事件：

```
void CCarInventory2Dlg::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // Change the car picture based on the selected tag
    CTreeCtrl *pTree = reinterpret_cast<CTreeCtrl *>(GetDlgItem(IDC_CAR_TREE));
    HTREEITEM hTree = pTree->GetSelectedItem();

    CString ItemSelected;
    CBitmap Bmp;

    ItemSelected = pTree->GetItemText(hTree);

    if( ItemSelected == "BH-733" )
    {
        Bmp.LoadBitmap(IDB_FOCUS);
        m_Picture.SetBitmap(Bmp);
    }
    else if (ItemSelected == "HD-394")
    {
        Bmp.LoadBitmap(IDB_EMPTY);
        m_Picture.SetBitmap(NULL);
    }
    else if (ItemSelected == "SD-397")
    {
        Bmp.LoadBitmap(IDB_EMPTY);
        m_Picture.SetBitmap(NULL);
    }
    else if (ItemSelected == "PD-304")
    {
        Bmp.LoadBitmap(IDB_GRANDMARQUIS);
        m_Picture.SetBitmap(Bmp);
    }
    else
    {
        Bmp.LoadBitmap(IDB_EMPTY);
        m_Picture.SetBitmap(NULL);
    }

    if (IsIconic())
    {
        SendMessage(WM_ICONERASEBKGND,
        reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);

        // Center icon in client rectangle
        int cxIcon = GetSystemMetrics(SM_CXICON);
        int cyIcon = GetSystemMetrics(SM_CYICON);
        CRect rect;
        GetClientRect(&rect);
        int x = (rect.Width() - cxIcon + 1) / 2;
        int y = (rect.Height() - cyIcon + 1) / 2;

        // Draw the icon
        dc.DrawIcon(x, y, m_hIcon);
    }
    else
        CDialog::OnPaint();
}

// The system calls this function to obtain the cursor to display while the user drags
// the minimized window.
HCURSOR CCarInventory2Dlg::OnQueryDragIcon()
{
    return static_cast<HCURSOR>(m_hIcon);
}

void CCarInventory2Dlg::OnCarSelectedChange(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMTREEVIEW pNMTreeView = reinterpret_cast<LPNMTREEVIEW>(pNMHDR);
    // TODO: Add your control notification handler code here

    *pResult = 0;

    CTreeCtrl *pTree = reinterpret_cast<CTreeCtrl *>(GetDlgItem(IDC_CAR_TREE));
    HTREEITEM hTree = pTree->GetSelectedItem();

    CString ItemSelected;
    CBitmap Bmp;

    ItemSelected = pTree->GetItemText(hTree);

    if( ItemSelected == "BH-733" )
    {
        m_Make.Format("%s", "Ford");
        m_Model.Format("%s", "Focus");
        m_Year = 2000;
        m_Doors = 4;
        m_Mileage = 2804;
        m_Transmission = 1;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = FALSE;
        m_CDPlayer = FALSE;
    }
    else if( ItemSelected == "HD-394" )
    {
        m_Make.Format("%s", "Ford");
        m_Model.Format("%s", "F150");
        m_Year = 2002;
        m_Doors = 4;
        m_Mileage = 28845;
        m_Transmission = 0;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = TRUE;
        m_CDPlayer = FALSE;
    }
    else if( ItemSelected == "SD-397" )
    {
        m_Make.Format("%s", "Daewoo");
        m_Model.Format("%s", "Lanos");
        m_Year = 2000;
        m_Doors = 4;
        m_Mileage = 94508;
        m_Transmission = 1;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = TRUE;
        m_CDPlayer = FALSE;
    }
    else if( ItemSelected == "PD-304" )
    {
        m_Make.Format("%s", "Mercury");
        m_Model.Format("%s", "Grand Marquis");
        m_Year = 2000;
        m_Doors = 4;
        m_Mileage = 109442;
        m_Transmission = 0;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = TRUE;
        m_Convertible = FALSE;
        m_Cassette = TRUE;
        m_CDPlayer = FALSE;
    }
    else
    {
        m_Make.Format("%s", "");
        m_Model.Format("%s", "");
        m_Year = 0;
        m_Doors = 0;
        m_Mileage = 0;
        m_Transmission = 0;
        m_AC = FALSE;
        m_AirBags = FALSE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = FALSE;
        m_CDPlayer = FALSE;
    }
    CRect RectPicture;
    m_Picture.GetWindowRect(&RectPicture);
    ScreenToClient(&RectPicture);
    InvalidateRect(&RectPicture);
    UpdateData(FALSE);
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_677_0.png)

- 6. 关闭它并返回到 MSVC

## 21.1.5 带位图或图标的树控件

位图可用于增强树控件上项的显示。每个树项都可以配置为在其左侧显示或不显示小图片。为此，可以声明一个 CImageList 变量并向其中添加图片。图像列表准备就绪后，可以调用 **CTreeCtrl::SetImageList()** 方法。其语法是：

```
CImageList* SetImageList(CImageList * pImageList, int nImageListType);
```

第一个参数 _pImageList_ 是指向 CImageList 变量的指针。_nImageListType_ 参数指定将使用的图像列表类型。可能的值为：

| 值类型 | 说明 |
|---|---|
| LVSIL_NORMAL | 图像列表由大图标组成 |
| LVSIL_SMALL | 图像列表由小图标组成 |
| LVSIL_STATE | 图像列表由状态图像组成 |

若要指定树项使用的图片，请调用 **CTreeCtrl::InsertItem()** 方法的以下版本之一：

```
HTREEITEM InsertItem(UINT nMask, LPCTSTR lpszItem, int nImage,
int nSelectedImage, UINT nState,
UINT nStateMask, LPARAM lParam,
HTREEITEM hParent, HTREEITEM hInsertAfter);
```

```
HTREEITEM InsertItem(LPCTSTR lpszItem, int nImage, int nSelectedImage,
HTREEITEM hParent = TVI_ROOT,
HTREEITEM hInsertAfter = TVI_LAST);
```

_nMask_ 参数指定用于设置列表项的值的类型。如前所述，_lpszItem_ 是当前项将显示的文本。

_nImage_ 的值是从图像列表中用于插入项的图像索引。_nSelectedImage_ 的值是在插入的项被选中或获得焦点时将显示的图像索引。

### 实践学习：在树控件上使用图像列表

- 1. 显示“添加资源”对话框并双击“位图”
- 2. 在“属性”中，将其 ID 更改为 IDB_IMGTREE
- 3. 设计如下：
- 4. 在对话框的头文件中，声明一个名为 ImgList 的私有 CImageList 变量
- 5. 要将图片分配给树项，请按如下方式更改对话框的 OnInitDialog() 事件：

![](img/8d750926e7c1e0d6ded8725292a4384d_678_0.png)

```
BOOL CCarInventory2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    HTREEITEM hItem, hCar;

    m_Picture.SetBitmap(NULL);
    ImgList.Create(IDB_IMGTREE, 16, 6, RGB(0, 0, 0));
    m_CarTree.SetImageList(&ImgList, TVSIL_NORMAL);

    hItem = m_CarTree.InsertItem("Car Listing", 0, 1, TVI_ROOT);
    hCar = m_CarTree.InsertItem("Economy", 2, 3, hItem);
    m_CarTree.InsertItem("BH-733", 4, 5, hCar); //
    m_CarTree.InsertItem("SD-397*", 4, 5, hCar); //
    m_CarTree.InsertItem("JU-538*", 4, 5, hCar);
    m_CarTree.InsertItem("DI-285", 4, 5, hCar);
    m_CarTree.InsertItem("AK-830*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Compact", 2, 3, hItem);
    m_CarTree.InsertItem("HG-490*", 4, 5, hCar);
    m_CarTree.InsertItem("PE-473*", 4, 5, hCar);
    hCar = m_CarTree.InsertItem("Standard", 2, 3, hItem);
    m_CarTree.InsertItem("SO-388*", 4, 5, hCar);
    m_CarTree.InsertItem("DF-498*", 4, 5, hCar);
    m_CarTree.InsertItem("IS-833*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Full Size", 2, 3, hItem);
    m_CarTree.InsertItem("PD-304*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Mini Van", 2, 3, hItem);
    m_CarTree.InsertItem("ID-497*", 4, 5, hCar);
    m_CarTree.InsertItem("RU-304*", 4, 5, hCar);
    m_CarTree.InsertItem("DK-905*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("SUV", 2, 3, hItem);
    m_CarTree.InsertItem("FE-948*", 4, 5, hCar);
    m_CarTree.InsertItem("AD-940*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Truck", 2, 3, hItem);
    m_CarTree.InsertItem("HD-394*", 4, 5, hCar);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 6. 测试应用程序

