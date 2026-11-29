```
```cpp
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

```
```cpp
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

```
```cpp
void COthersDlg::OnReportBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_REPORT;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```
```

# ## 21.3.6 List Control and Icons

A list control can be configured to display pictures that accompany either the columns, the list items, or both. If you want to display a bitmap on the column, you should declare and initialize a CImageList variable. Then call the CListCtrl::SetImageList() method and pass it as argument. If you plan to do this, and if you are using the first version of the CListCtrl::InsertColumn() method that takes an LV_COLUMN pointer as argument, then add the LVCF_IMAGE value to the mask variable and add the LVCFMT_IMAGE value to the fmt variable. To specify the image that will display on the column header, assign its index to the value of the image variable. Here is an example:

```
```cpp
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LV_COLUMN lvColumn;

    CImageList *mImageHeaders = new CImageList;

    ImageHeaders->Create(16, 16, ILC_MASK, 1, 1);
    ImgHeaders->Add(AfxGetApp())->LoadIcon(IDI_UP));
    ImageHeaders->Add(AfxGetApp())->LoadIcon(IDI_OSANGE));

    m_List.SetImageList(ImageHeaders, LVSIL_SMALL);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH | LVCF_IMAGE;
    lvColumn.fmt = LVCFMT_LEFT | LVCFMT_IMAGE;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
}
```
```