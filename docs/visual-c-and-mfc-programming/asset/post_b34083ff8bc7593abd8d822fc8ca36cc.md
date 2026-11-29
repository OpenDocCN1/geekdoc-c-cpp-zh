
![](img/8d750926e7c1e0d6ded8725292a4384d_690_0.png)

The iOrder member variable is used to identify the column addressed by the LVCOLUMN variable.

Besides, or instead of, the above version of the CListCtrl::InsertColumn() method, you can use the following version to create columns for the control:

```
int InsertColumn(int nCol, LPCTSTR lpszColumnHeading, int nFormat = LVCFMT_LEFT,
int nWidth = -1, int nSubItem = -1);
```

This version simplifies the first a little bit. The nCol argument is the index of the column that will be configured. The second argument, lpszColumnHeading, is the string that will be displayed on the column header. It follows the same rules as the LVCOLUMN::pszText member variable.

The optional nFormat argument is used to specify the horizontal alignment of the lpszColumnHeading text. It can be set to LVCFMT_LEFT for left alignment (the default), LVCFMT_CENTER for center alignment, or LVCFMT_RIGHT for right alignment. If you do not specify this argument, the text would be aligned to the left. The nWidth argument is used to set the width of the column header in pixels. If you do not want to specify this argument, pass it at -1. The nSubItem is used to set the index of the sub item used on the current column.

With the columns configured, you must provide a string that will be displayed under a particular column header for an item. To do this, you must first specify which item will use the information you are going to add. The InsertColumn() method returns an integer that is the index of the new item. You can use this returned value to identify the column whose information you are adding. Then to specify a string for each column of the current item, call the CListCtrl::SetItemText() method. Its syntax is:

```
BOOL SetItemText(int nItem, int nSubItem, LPCTSTR lpszText);
```

The nItem argument is the index of the column whose information you are adding. It can be the return value of a previously called InsertColumn(). The pieces of information for each item are stored in a 0-based array. The index of the current sub item is specified using the nSubItem argument. The lpszText is the actual text that will display under the column for the current item.

Here is an example:

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LV_COLUMN lvColumn;

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
    m_List.InsertColumn(0, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Profession";
    m_List.InsertColumn(1, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 80;
    lvColumn.pszText = "Fav Sport";
    m_List.InsertColumn(2, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Hobby";
    m_List.InsertColumn(3, &lvColumn);

    LVITEM lvItem;
    int nItem;

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 0;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Sandra C. Anschwitz";
    nItem = m_List.InsertItem(&lvItem);

    m_List.SetItemText(nItem, 1, "Singer");
    m_List.SetItemText(nItem, 2, "HandBall");
    m_List.SetItemText(nItem, 3, "Beach");

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 1;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Roger A. Miller";
    nItem = m_List.InsertItem(&lvItem);

    m_List.SetItemText(nItem, 1, "Footballer");
    m_List.SetItemText(nItem, 2, "Tennis");
    m_List.SetItemText(nItem, 3, "Teaching");

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 2;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Marie-Julie W. Gross";
    nItem = m_List.InsertItem(&lvItem);

    m_List.SetItemText(nItem, 1, "Student");
    m_List.SetItemText(nItem, 2, "Boxing");
    m_List.SetItemText(nItem, 3, "Programming");

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 3;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Ella Plus Roger";
    nItem = m_List.InsertItem(&lvItem);
    m_List.SetItemText(nItem, 1, "Architect");
    m_List.SetItemText(nItem, 2, "Ping-Pong");
    m_List.SetItemText(nItem, 3, "Songo");
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_692_0.png)

## 21.3.5 Views Transition

You can create a list control that displays its items in a single view or you allow the user to change from one view to another. As mentioned already, at design time or when programmatically creating the list control, you can set the initial view using either the View combo box to select a view's value or by adding one of the view styles. If you want to display only that initial view, you can stop there. Otherwise, you can provide a means of changing views.

Because the view displayed on a list control is part of its style, in order to programmatically change its view mode, you can first retrieve the control's style using the GetWindowLong() function. The GetWindowLong() function only retrieves the current style of the control. You may need to check it before changing it. This can be done by ANDing the value of the GetWindowLong() function with the LVS_TYPEMASK constant. After checking the view of the control, you can then change its style by calling the SetWindowLong() function. Here is an example:

```
void COthersDlg::OnIconBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_ICON;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

```
void COthersDlg::OnSmallIconBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_SMALLICON;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

```
void COthersDlg::OnListBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_LIST;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

```
void COthersDlg::OnReportBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_REPORT;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

## 21.3.6 List Control and Icons

A list control can be configured to display pictures that accompany either the columns, the list items, or both. If you want to display a bitmap on the column, you should declare and initialize a CImageList variable. Then call the CListCtrl::SetImageList() method and pass it as argument. If you plan to do this, and if you are using the first version of the CListCtrl::InsertColumn() method that takes an LV_COLUMN pointer as argument, then add the LVCF_IMAGE value to the mask variable and add the LVCFMT_IMAGE value to the fmt variable. To specify the image that will display on the column header, assign its index to the value of the image variable. Here is an example:

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LV_COLUMN lvColumn;

    CImageList *mImageHeaders = new CImageList;

    mImageHeaders->Create(16, 16, ILC_MASK, 1, 1);
    mImageHeaders->Add(AfxGetApp()->LoadIcon(IDI_UP));
    mImageHeaders->Add(AfxGetApp()->LoadIcon(IDI_ORANGE));

    m_List.SetImageList(mImageHeaders, LVSIL_SMALL);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH | LVCF_IMAGE;
    lvColumn.fmt = LVCFMT_LEFT | LVCFMT_IMAGE;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
    lvColumn.iImage = 0;
    m_List.InsertColumn(0, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 100;
    lvColumn.pszText = "Profession";
    m_List.InsertColumn(1, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH | LVCF_IMAGE;
    lvColumn.fmt = LVCFMT_LEFT | LVCFMT_IMAGE;
    lvColumn.iImage = 1;
    lvColumn.cx = 80;
    lvColumn.pszText = "Fav Sport";
    m_List.InsertColumn(2, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Hobby";
    m_List.InsertColumn(3, &lvColumn);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_694_0.png)

To use bitmaps or icons on a list control's items, you should first create bitmaps or icons. If you do not plan to use the Report view and you want to use bitmaps, you can create a long bitmap that will made of small pictures of the same size. Each picture will be used for each item. Normally, each picture should have a size of 16x16 or less. An example would be:

![](img/8d750926e7c1e0d6ded8725292a4384d_694_1.png)

This bitmap is made of 6 pictures of the same dimensions. If you do not plan to use the Report view and you plan to use icons, create each icon with a 16x16 size.
