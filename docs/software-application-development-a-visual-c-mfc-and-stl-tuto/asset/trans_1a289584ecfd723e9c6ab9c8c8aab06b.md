

![](img/6111abe16905abce988c6281cdf49178_996_0.png)

图 30.2 用于设置注释的 AnnotationDialog 对话框窗口，显示默认变量设置。

添加到 CAnnotation 类中，并按所示进行编辑。关于引入私有 CFont 变量和 CreateAnnotationFont() 方法的想法遵循 Chapman [1] 的工作。

```
void CAnnotation::CreateAnnotationFont(CFont &fAnnotationFont) const
{
    int iHeight = 0;        // height of display area
    int iItalic = 0;        // italic font: (0) regular, (1) italic
    int iWeight = FW_REGULAR; // weight corresponds to style

    // Check if a font has been selected
    if(m_strFont != "")
    {
        // Size
        iHeight = m_iSize;

        // Style
        if(m_strStyle == "Regular")
        {
            iItalic = 0;
            iWeight = FW_REGULAR;
        }
        else if(m_strStyle == "Italic")
        {
            iItalic = 1;
            iWeight = FW_REGULAR;
        }
        else if(m_strStyle == "Bold")
        {
            iItalic = 0;
            iWeight = FW_BOLD;
        }
        else if(m_strStyle == "Bold Italic")
        {
            iItalic = 1;
            iWeight = FW_BOLD;
        }
    }
    // Release the current font
    fAnnotationFont.Detach();

    // Create the font to be used
    fAnnotationFont.CreateFont(iHeight, 0, 0, 0, iWeight, iItalic,
        0, 0, DEFAULT_CHARSET, OUT_CHARACTER_PRECIS,
        CLIP_CHARACTER_PRECIS, DEFAULT_QUALITY,
        DEFAULT_PITCH | FF_DONTCARE,
        m_strFont);
}
```

CreateAnnotationFont() 函数在 FormatAnnotation() 函数内部被调用，其中成员变量“m_fAnnotationFont”以引用方式作为参数传入，假设局部标识为“fAnnotationFont”。待创建字体的属性被设置，然后在创建新字体（CreateFont()）之前分离现有字体（Detach()），从而导致调用环境中的变量（通常为“m_fAnnotationFont”）被更新。

既然 CreateAnnotationFont() 方法已添加到 CAnnotation 类中，则 FormatAnnotation() 函数中对后者的调用可以取消注释。为确认注释设置的状态，应为确定对话框按钮的 BN_CLICKED 事件消息添加一个事件处理程序函数，该函数将在以下部分中添加。

最后，为访问 CFont 变量，向 CAnnotation 类添加一个公共成员函数，原型为 CFont &CAnnotation::GetAnnotationFont(void)，并按所示进行编辑，以按引用返回成员变量。

```
CFont &CAnnotation::GetAnnotationFont()
{
    return m_fAnnotationFont;
}
```

### 30.3.2.5 为对话框窗口按钮添加功能

IDD_ANNOTATION_DLG 对话框窗口上的两个按钮为 OK 和 Cancel，其事件处理程序函数如表 30.4 所示。为 ID 为 ID_ANNOTATION_DLG_BTN_OK 的 OK 按钮的 BN_CLICKED 事件消息添加 OnAnnotationDlgBtnOk() 事件处理程序函数，并按所示进行编辑。OnCancel() 函数是 ID 为 IDCANCEL 的 Cancel 按钮的默认函数；此项可保持不变。

表 30.4 CAnnotationDialog 类的对象、ID、类和事件处理程序函数

| 对象 | ID | 类 | COMMAND 事件处理程序 |
| :--- | :--- | :--- | :--- |
| OK 按钮 | ID_ANNOTATION_DLG_BTN_OK | CAnnotationDialog | OnAnnotationDlgBtnOk() |
| Cancel 按钮 | IDCANCEL* | CAnnotationDialog | OnCancel() |

* IDCANCEL 是 Cancel 按钮的默认 ID。

```
void CAnnotationDialog::OnAnnotationDlgBtnOk()
{
    // TODO: Add your control notification handler code here
    // DiagramEng (start)
    // Check the value of all member vars
    UpdateData(TRUE); // TRUE => dlg wnd control vals updated to vars.
    // Check validity of font size arg.
    int size = atoi(m_strSize);
    if((size >= 1) && (size <= 1638))
    {
        // Print a CString msg.
        CString sMsg;
        CString sMsgTemp;
        sMsgTemp.Format("\n CAnnotationDialog::OnAnnotationDlgBtnOk()\t \n\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n m_strAnnotation\t = %s\n m_strFont\t = %s\n m_strStyle\t = %s\n m_strSize\t = %s\n m_strColor\t = %s\n",
        m_strAnnotation, m_strFont, m_strStyle, m_strSize,
        m_strColor);
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, MB_OK, 0);
        // Chain to base class version of the fn.
        CDialog::OnOK();
    }
    else
    {
        AfxMessageBox("\n The font size should be in the interval [1, 1638].\n", MB_OK, 0);
        return;
    }
    // DiagramEng (end)
}
```

(如果在编译时出现“未声明的对话框标识符”消息，则应在“AnnotationDialog.h”头文件顶部包含“Resource.h”头文件。不过，此处并非必需。)

现在，运行应用程序时，对话框窗口控件值将使用 UpdateData(TRUE) 更新到底层变量，并显示一个消息框（图 30.3），显示用于设置字体属性的相关变量的值；AfxMessageBox() 调用

![](img/6111abe16905abce988c6281cdf49178_998_0.png)

图 30.3 从 CAnnotationDialog::OnAnnotationDlgBtnOk() 函数内部生成的消息框，显示底层 CAnnotationDialog（对话框）类成员变量的值。

确认字体设置的调用在函数按预期工作后可以被注释掉。最后，如果用户输入正确，则调用函数的基类版本 CDialog::OnOK() 以关闭对话框窗口；否则，系统提示用户更改输入。

如果用户从调色板上的某个特定点调用上下文菜单并格式化注释，随后在调色板上完全相同的位置单击，则最近格式化的注释的值将出现在调用的对话框窗口中，验证 CDialogEngDoc::OnFormatAnnotation() 函数的正确行为；如果用户在不同位置单击，则会创建一个新的注释对象并将其添加到注释列表中。

## 30.4 向系统模型添加注释

既然已创建 CAnnotation 对象并将其地址存储在 CSystemModel 类的注释列表（list<CAnnotation*>）“m_listAnnotation”中，则需要在 CPoint 成员变量“m_ptPosition”指定的位置在屏幕上显示它。目前，CSystemModel 类的 DrawSystemModel() 函数遍历块和连接的列表，分别调用 DrawBlock() 和 DrawConnection()，在调色板上绘制块和连接对象。现在可以扩展 DrawSystemModel() 函数，以遍历注释对象列表“m_listAnnotation”，并在 CAnnotation 指针上调用 DrawAnnotation()，传入指针-to-CDC 参数“pDC”，如以下所示。

```
void CSystemModel::DrawSystemModel(CDC *pDC)
{
    int pen_color = RGB(0,0,0); // White = RGB (255,255,255), Black = RGB (0,0,0);
    int pen_width = 1; // thin = 1
    CString sMsg; // main msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.
    list<CAnnotation*>::iterator it_an; // m_listAnnotation iterator
    list<CBlock*>::iterator it_blk; // m_listBlock iterator
    list<CConnection*>::iterator it_con; // m_listConnection iterator
    // Iterate through the System Model lists drawing the stored entities.
    // -- SET UP THE PEN AND pDC -----
    // Create the pen
    CPen pen(PS_SOLID, pen_width, pen_color);
    // Select the pen as the drawing obj.
    // The value returned by SelectObject() is a ptr to the obj. being
    // replaced, i.e. an old-pen-ptr.
    CPen *pOldPen = pDC->SelectObject(&pen);
    // -- DRAW BLOCKS ----------------
    list<CBlock*> blk_list = GetBlockList(); // local block list
    // Check size of block list
    //sMsg.Format ("\n CSystemModel::DrawSystemModel(), size = %d\n",
    blk_list.size());
    // AfxMessageBox(sMsg, nType, nIDhelp);
    // Iterate through the block list
    for (it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        (*it_blk)->DrawBlock(pDC); // DrawBlock() called on the ptr-to-CBlock
    }
}
```

