

| 控件对象 | 变量名 | 类别 | 类型 |
| :--- | :--- | :--- | :--- |
| ID_ANNOTATION_DLG_CB_COLOR | m_crColor | 值 | CString |
| ID_ANNOTATION_DLG_CB_FONT | m_cfFontList | 控件 | CComboBox |
| | m_strFont | 值 | CString |
| ID_ANNOTATION_DLG_CB_SIZE | m_strSize | 值 | CString |
| ID_ANNOTATION_DLG_CB_STYLE | m_strStyle | 值 | CString |
| ID_ANNOTATION_DLG_EB_AN | m_strAnnotation | 值 | CString |

请注意，对于 ID 为 ID_ANNOTATION_DLG_CB_FONT 的控件，添加了两个变量，即 "m_cfFontList" 和 "m_strFont"。

## 30.3.2.4 为显示字体列表附加功能

目前，当用户运行应用程序时，可以查看“样式”、“大小”和“颜色”字段的组合框中的数据，但不能查看“字体”字段。需要添加功能以在字体组合框中显示字体列表，并涉及以下步骤：

- 1. 向 "AnnotationDialog.h" 头文件添加 EnumFontFamProc() 函数声明。
- 2. 向 "AnnotationDialog.cpp" 源文件添加 EnumFontFamProc() 函数定义。
- 3. 向 CAnnotationDialog 类添加 GenerateFonts() 函数。
- 4. 创建字体。

与前面列出的步骤类似的步骤最初出现在参考文献 [1] 的第 7 章“使用文本和字体”中，并在此基础上进行了少量修改以适应当前的 AnnotationDialog 对话框窗口。有兴趣的读者可以在实现以下步骤之前，先阅读描述字体列表代码底层功能的说明，并参考参考文献 [1] 中的材料进行实验，以便更全面地理解代码的功能和行为。

### 30.3.2.4.1 向 "AnnotationDialog.h" 添加 EnumFontFamProc() 函数声明

EnumFontFamiliesEx() 函数用于请求系统上可用字体的列表，并将函数名 EnumFontFamProc 作为参数，该函数是应用程序定义的回调函数，用于接收描述可用系统字体的数据 [2]。EnumFontFamiliesEx() 函数在以下内容中从 GenerateFonts() 内部调用。因此，向 "AnnotationDialog.h" 头文件添加回调函数的声明，原型如下，int CALLBACK EnumFontFamProc(LPENUMLOGFONT lplelf, LPNEWTEXTMETRIC lpntm, DWORD nFontType, long lParam)，如以下代码中粗体所示。（有关详细信息，请参见参考文献 [1]。）

```
#if !defined(AFX_ANNOTATIONDIALOG_H__26315A8C_66F3_40D8_A1F7_
D63C5FC40863__INCLUDED_)
#define AFX_ANNOTATIONDIALOG_H__26315A8C_66F3_40D8_A1F7_D63C5FC40863__
INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000
// AnnotationDialog.h : header file
//

// DiagramEng (start)
// Callback fn to get the list of fonts
int CALLBACK EnumFontFamProc(LPENUMLOGFONT lplf, LPNEWTEXTMETRIC lptm,
    DWORD nFontType, long lParam);
// DiagramEng (end)
////////////////////////////////////////

// CAnnotationDialog dialog

class CAnnotationDialog : public CDialog
{
// Construction
public:
    CAnnotationDialog(CWnd* pParent = NULL);   // standard constructor

// Dialog Data
//{{AFX_DATA(CAnnotationDialog)
enum { IDD = IDD_ANNOTATION_DLG };
CComboBox m_ctlFontList;
CString m_strAnnotation;
CString m_strFontName;
CString m_strStyle;
CString m_strSize;
CString m_strColor;
//}}AFX_DATA

// Overrides
// ClassWizard generated virtual function overrides
//{{AFX_VIRTUAL(CAnnotationDialog)
protected:
    virtual void DoDataExchange(CDataExchange* pDX);    // DDX/DDV support
//}}AFX_VIRTUAL

// Implementation
protected:
    // Generated message map functions
    //{{AFX_MSG(CAnnotationDialog)
    // NOTE: the ClassWizard will add member functions here
    //}}AFX_MSG
    DECLARE_MESSAGE_MAP()
};

//{{AFX_INSERT_LOCATION}}
// Microsoft Visual C++ will insert additional declarations immediately
// before the previous line.

#endif // !defined(AFX_ANNOTATIONDIALOG_H__26315ABC_86F3_4D08_A1F7_
    D63C5FC40863__INCLUDED_)
```

### 30.3.2.4.2 向 "AnnotationDialog.cpp" 添加 EnumFontFamProc() 函数定义

按所示手动向 "AnnotationDialog.cpp" 源文件添加 EnumFontFamProc() 函数定义。此函数获取字体列表并将其添加到 AnnotationDialog 窗口上的组合框中；声明并使用指向 CAnnotationDialog 的指针来访问组合框控件 "m_ctlFontList"，在其中添加字体名称字符串（AddString()）（有关详细信息，请参见参考文献 [1]）。

```
// DiagramEng (start)
// Callback fn to get the list of fonts
int CALLBACK EnumFontFamProc (LPENUMLOGFONT lpfelf, LPNEWTEXTMETRIC lpntm,
    DWORD nFontType, long lParam)
{
    // Create a pointer to the dlg wnd.
    CAnnotationDialog *pWnd = (CAnnotationDialog*)lParam;

    // Add the font name to the list box
    pWnd->m_ctlFontList.AddString(lpfelf->elfLogFont.lfFaceName);

    return 1;
}
// DiagramEng (end)
```

### 30.3.2.4.3 向 CAnnotationDialog 类添加 GenerateFonts() 函数

前面给出的回调函数用于将字体添加到组合框中的字体列表，但需要使用 EnumFontFamiliesEx() 函数从 CAnnotationDialog（对话框）类的某个函数中调用此函数。因此，向 CAnnotationDialog 类添加一个新的私有成员函数，原型为 void CAnnotationDialog::GenerateFonts (void)，并按所示编辑该函数。

```
void CAnnotationDialog::GenerateFonts ()
{
    int cnt;
    int nFonts;
    CString sNameCurrent;
    CString sNamePrevious = "";
    LOGFONT lf;

    // Init struct
    lf.lfCharSet = DEFAULT_CHARSET;
    strcpy(lf.lfFaceName, "");

    // Clear combo box
    m_ctlFontList.ResetContent ();

    // Device Context
    CClientDC dc (this);

    // Enumerate
    ::EnumFontFamiliesEx ((HDC) dc, &lf, (FONTENUMPROC)
        EnumFontFamProc, (LPARAM) this, 0);

    // Get Font Count
    nFonts = m_ctlFontList.GetCount ();

    // Loop in reverse searching for and deleting duplicate entries
    for(cnt = nFonts; cnt > 0; cnt--)
    {
        // Current Font
        m_ctlFontList.GetLBText( (cnt - 1), sNameCurrent );
        // numbering from 0 to cnt - 1
        // Check Duplicate
        if (sNameCurrent == sNamePrevious)
        {
            m_ctlFontList.DeleteString( (cnt - 1) );
            // delete font
        }
        // Update Font
        sNamePrevious = sNameCurrent;
    }
}
```

GenerateFonts 函数使用函数指针参数 EnumFontFamProc 调用 EnumFontFamiliesEx() 函数，以获取可用系统字体的列表。循环从字体列表的末尾开始迭代，并删除任何重复条目（如参考文献 [1] 所示）。

现在，GenerateFonts 函数需要从对话框初始化函数中调用，因为它不能从 CAnnotation::FormatAnnotation() 内部调用。因此，调用 ClassWizard，选择类名为 CAnnotationDialog 的“消息映射”选项卡，并为 WM_INITDIALOG 消息添加事件处理程序函数，并按所示粗体编辑代码。

```
BOOL CAnnotationDialog::OnInitDialog()
{
    CDialog::OnInitDialog();
    // TODO: Add extra initialization here
    // DiagramEng (start)
    // Initialization that must be performed here and that cannot be done
    // in CAnnotation::FormatAnnotation()
    // Generate the fonts for the "m_ctlFontList" dialog control
    GenerateFonts();
    UpdateData(FALSE); // FALSE => var values updated to dlg wnd controls
    // DiagramEng (end)
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

调用私有 GenerateFonts() 函数以生成由变量 "m_ctlFontList" 表示的组合框控件中的字体，然后使用 UpdateData(FALSE) 将基础类变量值更新到对话框窗口控件中，如图 30.2 所示。

### 30.3.2.4.4. 创建字体

现在，要创建字体，需要向 CAnnotation 类添加一个私有 CFont 变量和一个公共 CreateAnnotationFont() 函数。因此，添加一个名为 "m_fAnnotationFont" 的私有 CFont 变量和一个公共常量成员函数，原型为 void CAnnotation::CreateAnnotationFont(CFont &fAnnotationFont) const，

