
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

- 7. Save All

## 21.1.4 Tree Control Messages

Most messages of the tree controls are notification messages that are sent to its parent window. For example, the `NM_CLICK` message is sent to the dialog box or the form that acts as the parent, that the tree control has been clicked. If click was done with the right mouse button, the `NM_RCLICK` message is sent instead. In the same way, if the user double-clicks the control an `NM_DBLCLK` message is sent. If the user double-clicked with the right mouse button, the `NM_DBCLCLK` message is sent.

As mentioned already, the user has the ability to expand a node that has at least one child. When the user initiates an action that would expand a node, the tree control sends a `TVN_ITEMEXPANDING`. After the item has expanded, the control sends the `TVN_ITEMEXPANDED` message.

### Practical Learning: Using Tree Control Messages

- 1. On the dialog box, right-click the tree control and click Add Event Handler...
- 2. In the Message Type list box, click `TVN_SELCHANGED`. In the Class List, make sure CCarInventory2Dlg is selected
- 3. In the Function Handle Name, change the name to `OnCarSelectedChange` and click Add And Edit
- 4. Implement the OnPaint and the OnCarSelectedChange events as follows:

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

- 5. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_677_0.png)

- 6. Close it and return to MSVC

## 21.1.5 Tree Control With Bitmaps or Icons

Bitmaps can be used to enhanced the display of items on a tree control. Each tree item can be configured to display or not to display a small picture on its left. To do this, you can declare a CImageList variable and add pictures to it. Once the image list is ready, you can call the **CTreeCtrl::SetImageList()** method. Its syntax is:

```
CImageList* SetImageList(CImageList * pImageList, int nImageListType);
```

The first argument, _pImageList_, is a pointer to a CImageList variable. The _nImageListType_ argument specifies the type of image list that will be used. The possible values are:

| Value Type | Description |
|---|---|
| LVSIL_NORMAL | The image list is made of large icons |
| LVSIL_SMALL | The image list is made of small icons |
| LVSIL_STATE | The image list is made of state images |

To specify the pictures used for a tree item, call one of the following versions of the **CTreeCtrl::InsertItem()** methods:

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

The _nMask_ argument specifies the type of value used to set on the list item. As seen already, the _lpszItem_ is the text that will be displayed for the current item.

The value of _nImage_ is the index of the image used for the item being inserted from the image list. The _nSelectedImage_ value is the index of the image that will display when the inserted item is selected or has focus.

### Practical Learning: Using an Image List on a Tree Control

- 1. Display the Add Resource dialog box and double-click Bitmap
- 2. On the Properties, change its ID to IDB_IMGTREE
- 3. Design is as follows:
- 4. In the header file of the dialog, declare a private CImageList variable and name it ImgList
- 5. To assign the pictures to the tree items, change the OnInitDialog() event of the dialog box as follows:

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

- 6. Test the application
