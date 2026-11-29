

创建列表时，其项目将按字母顺序排序，以项目文本为参考。即使您稍后添加项目，它们也会按适当顺序插入。此排序功能在设计时由 Sort 组合框控制。默认情况下，列表控件的项目按字母顺序排序，使用 Ascending 值或 LVS_SORTASCENDING 样式。如果您希望它们按逆字母顺序排序，请将此属性设置为 Descending 或使用 LVS_SORTDESCENDING 样式创建控件。

## 21.3.3 列表控件的项目

在可视化添加或动态创建列表控件后，您可能接下来的操作是使用所需项目填充控件。这可以通过调用 CListCtrl::InsertItem() 方法来完成。其语法之一如下：

```
int InsertItem(const LVITEM* pItem);
```

此版本需要 LVITEM 指针作为参数。LVITEM 结构定义如下：

```
typedef struct _LVITEM {
    UINT mask;
    int iItem;
    int iSubItem;
    UINT state;
    UINT stateMask;
    LPTSTR pszText;
    int cchTextMax;
    int iImage;
    LPARAM lParam;
#if (_WIN32_IE >= 0x0300)
    int iIndent;
#endif
} LVITEM, FAR*LPLVITEM;
```

mask 成员变量用于指定要为当前项目设置的值的类型。

iItem 的值指定正在更改的项目的索引。第一个项目的索引为 0，第二个为 1，以此类推。iSubItem 成员变量是当前值的子项目索引。如果当前项是主项，则 iSubItem 存储在基于 0 的数组中。如果它是子项目，则存储在基于 1 的数组中。

pszText 成员变量是将显示为项目的字符串。您可以通过向 cchTextMax 变量赋值来指定此文本的长度。

初始化 LVITEM 变量后，您可以将其传递给 InsertItem() 方法，以将其作为新项目添加到列表中。下面是一个创建项目并以列表视图显示的示例：

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();
    // TODO: Add extra initialization here
    LVITEM lvItem;
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 0;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Sandra C. Anschwitz";
    m_List.InsertItem(&lvItem);
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 1;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Roger A. Miller";
    m_List.InsertItem(&lvItem);
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 2;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Marie-Julie W. Gross";
    m_List.InsertItem(&lvItem);
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 3;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Ella Pius Roger";
    m_List.InsertItem(&lvItem);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_687_0.png)

LVITEM 结构的 state 成员变量指定对新项目执行的操作。例如，添加项目后，您可能希望在剪切和粘贴操作之前为其做删除准备，在这种情况下，您会将其值设置为 LVIS_CUT。如果项目涉及拖放操作，可以将其状态值设置为 LVIS_DROPHILIGHTED。要为项目设置焦点，请将其状态值设置为 LVIS_FOCUSED。具有 LVIS_SELECTED 状态值的项目将被选中。

除了 CListCtrl::InsertItem() 方法的上述版本外，CListCtrl 类还提供了另一个版本：

```
int InsertItem(int nItem, LPCTSTR lpszItem);
```

这是早期版本的一个良好简化。nItem 参数是要添加的新项目的索引。与 LVITEM::iItem 成员变量类似，如果该项将是主项，则此参数的值为 0。lpszItem 值是将用于引导当前项目的字符串。

## 21.3.4 报表视图

无论您使用哪个版本，**InsertItem()** 方法都允许您控制控件的图标、小图标或列表视图中将显示的项目。如果您计划以报表视图显示列表（或允许用户在各种视图之间切换），并且希望为每个项目提供更多信息，则必须为每个项目“创建”信息报表。

在列表控件可用的各种视图中，有一种可以显示列。此视图称为报表视图。此视图对列表视图不是必需的，但它是唯一提供列表中项目更详细信息的视图。如果您计划在列表控件上显示该视图，则应创建列。（或者，您可以省略创建列，而是单独提供列标题，这可以使用 **CHeaderCtrl** 类来完成。否则，列表控件为其报表视图提供创建列的方法。）

要创建列表控件的列，可以使用 **CListCtrl::InsertColumn()** 方法。其语法之一如下：

```
int InsertColumn(int nCol, const LVCOLUMN* pColumn);
```

_nCol_ 参数是此调用将创建的列的索引。

_pColumn_ 参数是一个 **LVCOLUMN** 指针。该结构定义如下：

```
typedef struct _LVCOLUMN {
    UINT mask;
    int fmt;
    int cx;
    LPSTR pszText;
    int cchTextMax;
    int iSubItem;
#if (_WIN32_IE >= 0x0300)
    int iImage;
    int iOrder;
#endif
} LVCOLUMN, FAR *LPLVCOLUMN;
```

_mask_ 成员变量用于指定要使用此 **LVCOLUMN** 变量定义的列属性。

_fmt_ 成员变量用于格式化列的文本。例如，它可以用于将列文本对齐到左侧（默认 **LVCFMT_LEFT**）、中心（**LVCFMT_CENTER**）或右侧（**LVCFMT_RIGHT**）。如果您未为此成员变量设置值，则文本将对齐到左侧。如果您计划为此变量设置值，则请为 _mask_ 成员变量添加 **LVCF_FMT** 值。

_cx_ 变量用于指定列文本占用的宽度。如果您未为此属性设置值，则列最初会显得非常窄，以至于其文本无法显示。因此，除非您有充分理由省略它，否则应始终指定此变量的值。如果您计划为此属性设置值，则请向 _mask_ 成员变量添加 **LVCF_WIDTH** 值。

pszText 是将显示为列文本的字符串。与所有其他成员变量一样，此变量不是必需的，但除了限制列标题的矩形之外，此成员可能是列最重要的特征，因为它会告知用户此列的用途。此变量的字符串可以作为以 null 结尾的值提供。与 MFC 应用程序中使用的所有其他字符串一样，此字符串也可以是字符串表项的值。它也可以从字符串数组中检索。要为此成员变量设置值，请向 mask 变量添加 LVCF_TEXT 值。此字符串的长度可以通过向 cchTextMax 成员变量赋值来指定。

初始化 LVCOLUMN 变量后，将其作为 CListCtrl::InsertColumn() 的第二个参数传递。下面是一个示例：

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LVCOLUMN lvColumn;

    int nCol;

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
    nCol = m_List.InsertColumn(0, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 100;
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

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

