

BOOL CScaleDialog::OnInitDialog()
{
    CDialog::OnInitDialog();

    CListBox* plistBox = static_cast<CListBox*>(GetDlgItem(IDC_SCALE_LIST));
    CString scaleStr;
    for(int i = 1 ; i <= 8 ; ++i)
    {
        scaleStr.Format(_T("% Scale %d"), i);
        plistBox->AddString(scaleStr);
    }
    plistBox->SetCurSel(m_Scale); // Set current scale

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}

你添加的第一行代码通过调用对话框类的 GetDlgItem() 成员获取列表框控件的指针。这继承自 MFC 类 CWnd。它返回类型为 CWnd* 的指针，因此你将其强制转换为 CListBox* 类型，即定义列表框的 MFC 类的指针。

使用对话框的 CListBox 对象的指针后，你在 for 循环中反复使用 AddString() 成员来添加定义比例因子列表的行。列表框中的每个条目都是通过调用 scaleStr 对象的 Format() 成员生成的。for 循环后面的语句将列表框中当前选中的条目设置为与 m_Scale 的值对应。这些条目按输入顺序出现在列表框中，因此对话框的显示效果如图 18-15 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1136_0.png)

列表中的每个条目都关联一个从零开始的索引值，该值通过 DDX 机制自动存储在 CScaleDialog 的 m_Scale 成员中。因此，如果你在列表中选择第三个条目，m_Scale 将被设置为 2。

## 显示对话框

对话框由你在 Sketcher 之前版本中添加到 CSketcherView 的 OnViewScale() 处理程序显示。你只需修改此函数以处理使用列表框的新对话框，其代码如下：

```
void CSketcherView::OnViewScale()
{
    CScaleDialog dlg; // Create a dialog object
    dlg.m_Scale = m_Scale - 1; // Pass the view scale to the dialog
    if(dlg.DoModal() == IDOK)
    {
        m_Scale = 1 + dlg.m_Scale; // Get the new scale
        ResetScrollSizes(); // Adjust scrolling to the new scale
        InvalidateRect(0); // Invalidate the whole window
    }
}
```

因为列表中选中条目的索引值是从零开始的，所以在向 CScaleDialog 对象设置值时，必须将当前比例值减一。你还需要将从对话框获得的值加一，以获取要存储在视图中的实际比例值。在视图的状态栏中显示此值的代码与之前完全相同。处理比例因子的其余代码已完成，无需更改。在重新添加 ScaleDialog.h 的 #include 指令后，你可以构建并运行此版本的 Sketcher，查看列表框的实际效果。

## 使用编辑框控件

你可以使用编辑框控件在 Sketcher 的草图中添加注释。你需要一个新的元素类型 CText，它对应一个文本字符串，以及一个额外的菜单项来设置用于创建元素的 TEXT 模式。因为文本元素只需要一个参考点，所以你可以在视图类的 OnLButtonDown() 处理程序中创建它。你还需要在 Element 菜单中添加一个新条目来设置 TEXT 模式。你将按以下顺序将此文本功能添加到 Sketcher：

- 1. 创建带有用于输入的编辑框控件的对话框资源及其关联类。
- 2. 添加新菜单项。
- 3. 添加打开用于创建元素的对话框的代码。
- 4. 添加对 CText 类的支持。

### 创建编辑框资源

在资源视图中，右键单击 Dialog 文件夹，从弹出菜单中选择 Insert Dialog 来创建新的对话框资源。将新对话框的 ID 更改为 IDD_TEXT_DLG，标题文本更改为 Enter Text。

要添加编辑框，请从控件列表中选择编辑控件图标，然后单击对话框中要放置它的位置。你可以通过拖动其边框来调整编辑控件的大小，并通过在对话框中拖动整个控件来更改其位置。你可以右键单击并从弹出菜单中选择 Properties 来显示编辑框的属性。你可以先将其 ID 更改为 IDC_EDIT_TEXT，如图 18-16 所示。

此时，此控件的一些属性值得关注。首先，选择 Multiline 属性。将其值设置为 True 将创建一个多行编辑框，你输入的文本可以跨多行。这样你可以输入一长行文本，它仍将在编辑框中完整可见。Align text 属性确定

文本在多行编辑框中的定位方式。这里 Left 值即可，但你也可以选择 Center 和 Right。

如果将 `Want return` 属性的值更改为 `True`，则在控件中输入文本时按键盘上的 Enter 键会将回车字符插入文本字符串。这样，如果你想将文本分成多行显示，就可以分析该字符串。你不希望产生这种效果，因此将属性值保留为 `False`。在这种情况下，按 Enter 键的效果是选择默认控件（即 OK 按钮），因此按 Enter 键会关闭对话框。

如果将 `Auto HScroll` 属性的值设置为 `False`，则在输入文本并到达控件边缘时，编辑框中会自动换行到下一行。但是，这仅用于编辑框中的可见性——它不会影响字符串的内容。你也可以将 `Auto VScroll` 属性的值更改为 `True`，以允许文本超出控件中可见的行数。如果将 Vertical Scroll 属性设置为 `True`，编辑控件将配备一个滚动条，允许你滚动文本。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1138_0.png)

设置完编辑框的属性后，关闭其 Properties 窗口。通过选择 Format > Tab Order 菜单项或按 Ctrl+D，确保编辑框在制表顺序中排在第一位。然后，你可以通过选择 Test Dialog 菜单项或按 Ctrl+T 来测试对话框。对话框如图 18-17 所示。

你甚至可以在测试模式下向对话框输入文本以查看其工作方式。单击 OK 或 Cancel 按钮会关闭对话框。

### 创建对话框类

保存对话框资源后，你可以创建与资源对应的合适的对话框类，可以将其命名为 `CTextDialog`。为此，在资源视图中右键单击对话框，从弹出菜单中选择 Add Class。基类应为 `CDialog`。接下来，你可以在类视图中右键单击类名，从弹出菜单中选择 Add > Add Variable，向 `CTextDialog` 类添加控件变量。将 `IDC_EDIT_TEXT` 选择为控件 ID，将 `Value` 选择为类别。将新变量命名为 `m_TextString`，并将其类型保留为 `CString` —— 在完成对话框类后，你将了解此类。你还可以在 Max chars 编辑框中为其指定最大长度，如图 18-18 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1138_1.png)

长度为 100 对你的需求来说绰绰有余。你在此处添加的变量会通过 DDX 机制自动从控件中输入的数据进行更新。你可以单击 Finish 在 CTextDialog 类中创建该变量，并关闭 Add Member Variable 向导。

## CString 类

你已经在 Sketcher 中几次使用了 CString 对象，但它远不止你目前所见的这些。CString 类提供了一种非常方便且易于使用的字符串处理机制，可在几乎任何需要字符串的地方使用。更准确地说，你可以使用 CString 对象来代替类型为 const char* 的字符串（这是原生 C++ 中字符字符串的常用类型），或类型为 LPCTSTR 的字符串（这是 Windows API 函数中经常出现的类型）。

CString 类提供了多个重载运算符，如下表所示，可轻松处理字符串。

| 运算符 | 用法 |
| :--- | :--- |
| = | 将一个字符串复制到另一个字符串，例如：str1 = str2; str1 = _T("A normal string"); |
| + | 连接两个或多个字符串，例如：str1 = str2 + str3 + _T("more"); |
| += | 将字符串追加到现有的 CString 对象，例如：str1 += str2; |
| == | 比较两个字符串是否相等，例如：if (str1 == str2) // 执行某些操作... |
| < | 测试一个字符串是否小于另一个字符串。 |
| <= | 测试一个字符串是否小于或等于另一个字符串。 |
| > | 测试一个字符串是否大于另一个字符串。 |
| >= | 测试一个字符串是否大于或等于另一个字符串。 |

上表中的变量 str1 和 str2 都是 CString 对象。

CString 对象会根据需要自动增长，例如在向现有对象末尾添加额外字符串时。例如：

```
CString str = _T("A fool and his money ");
str += _T("are poor partners.");
```

第一条语句声明并初始化对象 str。第二条语句向 str 追加一个额外字符串，因此 str 的长度会自动增加。

