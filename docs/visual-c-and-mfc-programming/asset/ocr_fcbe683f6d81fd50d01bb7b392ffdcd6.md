```
```
//{{NO_DEPENDENCIES)
// Microsoft Developer Studio generated include file.
// Used by Controls Fundamentals.rc
#define IDD_ABOUTBOX 100
#define IDD_CONTROLSFUNDAMENTALS_FORM 101
#define IDR_MAINFRAME 128
#define IDR_CONTROLTYPE 129
#define IDD_DIALOG1 100
#define IDC_LIST1 1001
#define IDC_SCROLLBAR1 1002
#define IDC_EDIT1 1003
// Next default values for new objects
//
#ifdef APSTUDIO_INVOKED
#ifndef APSTUDIO_READONLY_SYMBOLS
#define _APS_3D_CONTROLS 1
#define _APS_NEXT_RESOURCE_VALUE 130
#define _APS_NEXT_COMMAND_VALUE 32771
#define _APS_NEXT_CONTROL_VALUE 1004
#define _APS_NEXT_SYMED_VALUE 101
#endif
#endif
```
```

If you visually add controls to your application, their identifiers are automatically added to this file. Even if you change the identifier of the control, Visual C++ updates this file. You can also manually add identifiers to this file, provided you know why you are doing that.

If you are programmatically creating a control using the CreateWindow() or the CreateWindowEx() functions, you do not need to specify the identifier. If you are programmatically creating a control, you can locally set an identifier by specifying a (randomly selected) decimal or hexadecimal number as the nID argument of the Create() or the second version of the CreateEx() methods. Here are examples:

```
```
BOOL CBordersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CWnd* btnApply = new CWnd;
    RECT Recto = { 12, 16, 128, 64};
    btnApply->Create("BUTTON", "&Apply", WS_CHILD | WS_VISIBLE,
    Recto, this, 0x10);
    CWnd* btnDismiss = new CWnd;
    btnDismiss->Create("BUTTON", "&Dismiss", WS_CHILD | WS_VISIBLE,
    CRect(12, 68, 128, 120), this, 258);
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```
```