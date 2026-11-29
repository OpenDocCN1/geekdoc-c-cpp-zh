

## 实用学习：创建编辑框

- 1. 显示窗体

- 2. 在“控件”工具栏上，单击“编辑控件”按钮，然后单击“雇佣日期”标签右侧

- 3. 使用编辑控件和其他标签，按如下方式完成窗体：

![](img/8d750926e7c1e0d6ded8725292a4384d_498_0.png)

- 4. 在主菜单上，单击“布局”或“格式”，然后单击“Tab 顺序”

- 5. 单击“雇佣日期”编辑框在其中放置数字 1，并按如下方式排列其余的 Tab 序列：

![](img/8d750926e7c1e0d6ded8725292a4384d_498_1.png)

- 6. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_499_0.png)

- 7. 返回 MSVC

## 16.2.2 编辑控件特性

编辑框是基于 **CEdit** 类的控件。因此，要以编程方式创建编辑框，请使用其（默认）构造函数声明 **CEdit** 类型的变量。要定义此控件的特性，可以调用 **CEdit::Create()** 方法。其语法是：

```
BOOL Create(DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);
```

编辑框的内容，即其值，是一个字符串。它可以被视为以 null 结尾的常量（**LPCTSTR**）或 **CString** 值。

与设计期间添加的其他每个控件一样，您应该关注编辑框的标识符。放置在窗体或对话框上的第一个编辑框的标识符为 IDC_EDIT1。第二个将标识为 IDC_EDIT2，以此类推。强烈建议为每个控件赋予有意义且易于理解的标识符。例如，如果编辑框用于接收或显示地址，可以将其标识符设置为 IDC_ADDRESS。如果编辑框用于输入电子邮件地址，可以将其 ID 更改为 IDC_EMAILADDRESS 或 IDC_EMAIL_ADDRESS。标识符最多应包含 30 个字符。请注意，ID 中包含 C，代表 Control。

如果您计划在代码中访问编辑框，应该为其创建一个变量。该变量可以是 **CEdit** 或 **CString** 对象。区别在于，如果您想将控件作为 MFC 类来访问，应将变量创建为 **CEdit** 对象。如果您更关心控件的值（作为字符串），应将变量声明为 **CString**。幸运的是，您可以为同一控件添加两个变量。

对程序员和用户而言，编辑控件最重要的特性可能是它正在显示或可以显示的文本。添加 Edit 控件时，Visual C++ 6 显示“Edit”，Visual C++ 7 显示“Sample edit box”。此文本不是控件的一部分，控件出现时也不显示。它只是一个指示符。

如果用户想要更改编辑框的文本，并且控件允许更改，则必须先单击控件，这会在编辑框中放置一个插入符号。插入符号是一个闪烁的 I 形光标，用于提醒用户知道哪个编辑控件将接收所做的任何更改。这意味着，如果用户开始键入，插入符号所在的编辑控件将显示其值的变化。带有插入符号的编辑框被认为具有焦点。如前所述，用户通过单击编辑框将焦点赋予它。请记住，如果伴随编辑框的标签具有访问键，用户也可以通过按访问键将焦点赋予编辑控件。还要记住，您可以通过调用 SetFocus() 方法以编程方式将焦点赋予编辑控件。

随时可以查找编辑控件中包含的文本，并且可以使用多种技术。我们已经了解了如何通过调用 CWnd::GetDlgItem() 方法获取控件的句柄。调用此方法后，可以使用 CWnd::GetWindowText() 方法查找编辑框中包含的文本。以下是一个示例：

```
void CEditBoxDlg::CreateName()
{
    CEdit *editFirstName, *editLastName, *editFullName;
    CString FirstName, LastName;
    char FullName[40];

    editFirstName = reinterpret_cast<CEdit *>(GetDlgItem(IDC_FIRST_NAME));
    editLastName = reinterpret_cast<CEdit *>(GetDlgItem(IDC_LAST_NAME));
    editFullName = reinterpret_cast<CEdit *>(GetDlgItem(IDC_FULL_NAME));

    editFirstName->GetWindowText(FirstName);
    editLastName->GetWindowText(LastName);

    sprintf(FullName, "%s %s", FirstName, LastName);
    editFullName->SetWindowText(FullName);
}

void CEditBoxDlg::OnButtonDblClk(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CreateName();

    CDialog::OnButtonDblClk(nFlags, point);
}
```

获取编辑控件文本的另一种技术是调用 CWnd::GetDlgItemText() 方法。它提供以下两种语法：

```
int GetDlgItemText( int nID, LPTSTR lpStr, int nMaxCount ) const;
int GetDlgItemText( int nID, CString& rString ) const;
```

nID 参数是要检索其文本的控件的标识符。lpStr 或 rString 是编辑框中文本的返回值。它必须作为字符串变量提供。如果使用以 null 结尾的变量，请传递第三个参数 nMaxCount，该参数指定字符串的最大长度。以下是一个示例：

```
void CFormView1View::OnButton1()
{
    // TODO: Add your control notification handler code here
    CString Edit1, Edit2, Result;

    GetDlgItemText(IDC_EDIT1, Edit1);
    GetDlgItemText(IDC_EDIT2, Edit2);
    Result = Edit1 + " + " + Edit2;

    SetDlgItemText(IDC_EDIT3, Result);
}
```

如前所述，编辑框可用于向用户请求信息。如果要防止用户更改编辑框的值，可以将其设置为只读。这可以通过将 ReadOnly 属性设置为 True 或选中其复选框来完成。要以编程方式执行此操作，请调用 CEdit::SetReadOnly() 方法。

如果编辑框不是“只读”，即它允许用户更改其值，则用户必须先将其设置为焦点。当编辑框具有焦点时，它会显示一个闪烁的插入符号。默认情况下，插入符号是 I 形光标。如果要使用不同的插入符号，有多种选项。您可以通过调用 CWnd::CreateGrayCaret() 方法将插入符号从 I 形光标更改为更宽或更饱满的灰色插入符号。其语法是：

```
void CreateGrayCaret( int nWidth, int nHeight );
```

此方法允许您为灰色闪烁插入符号指定宽度和高度。创建插入符号后，要显示它，请调用 CWnd::ShowCaret() 方法。其语法是：

```
void ShowCaret( );
```

以下是一个示例：

```
BOOL CSolidCaretDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Username.CreateGrayCaret(5, 15);
    m_Username.ShowCaret();

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_501_0.png)

上述插入符号显示为灰色。如果要使插入符号完全为黑色，可以调用 **CWnd::CreateSolidCaret()** 方法。其语法是：

```
void CreateSolidCaret( int nWidth, int nHeight );
```

此方法创建一个 nWidth x nHeight 尺寸的矩形插入符号。以下是一个示例：

```
BOOL CSolidCaretDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Username.CreateSolidCaret(5, 15);
    m_Username.ShowCaret();

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

要提供设计更好的插入符号，可以调用 **CWnd::CreateCaret()** 方法。其语法是：

```
void CreateCaret(CBitmap* pBitmap);
```

在调用此方法之前，可以先设计一个位图，加载它，然后将其作为 pBitmap 参数传递。初始化和加载位图后，要在编辑框中显示它，请调用 CWnd::ShowCaret() 方法。以下是一个示例：

```
BOOL CDialogCaret::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CEdit* pEditTitle = new CBitmap;
    CBitmap *pBitmap = new CBitmap;

    editBookTitle = reinterpret_cast<CEdit *>(GetDlgItem(IDC_BOOK_TITLE));

    pBitmap->LoadBitmap(IDB_MP_CARET);
    editBookTitle->CreateCaret(pBitmap);
    editBookTitle->ShowCaret();

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_502_0.png)

