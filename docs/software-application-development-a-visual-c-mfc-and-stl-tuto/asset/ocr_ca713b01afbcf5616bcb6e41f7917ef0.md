Note also that upon compilation of the code, the following error is reported: “error C2065: ‘IDD_CONSTANT_BLK_DLG’: undeclared identifier” To resolve this, add #include “Resource.h” at the top of the “ConstantBlockDialog.h” header file as shown in bold in the following.

```
#if !defined(AFX_CONSTANTBLOCKDIALOG_H__EAF2C435_59B6_4653_
B7C0_5C7B656D7064__INCLUDED_)
#define AFX_CONSTANTBLOCKDIALOG_H__EAF2C435_59B6_4653_
B7C0_5C7B656D7064__INCLUDED_
INCLUDED_
#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000

#include "Resource.h" // rgd. since resources are used to build the dlg.
wnd.

// ConstantBlockDialog.h : header file
//
/////////////////////////////////////////////////////////////////////////////
// CConstantBlockDialog dialog

class CConstantBlockDialog : public CDialog
{
{
// Construction
public:
//
//{{AFX_INSERT_LOCATION}}
// Microsoft Visual C++ will insert additional declarations immediately
// before the previous line.

#endif // !defined(AFX_CONSTANTBLOCKDIALOG_H__EAF2C435_59B6_4653_
B7C0_5C7B656D7064__INCLUDED_)
```

# 9.3.1.7 Combined Left-Button-Down and Left-Button-Double-Click Problem

A runtime error occurred! If the user places a Constant block on the palette and then double-clicks the block, ignoring the CConstantBlockDialog window, strangely a connector seems to be drawn from the block position toward the OK button of the block-parameter-input dialog window, as shown in Figure 9.3a. If the user then moves the ConstantBlockDialog window away, the connector is clearly visible, as shown in Figure 9.3b.

What has happened is that although a double-click event has occurred, the left button has still been pressed down and released: i.e. both left-button-down and left-button-up events have also occurred. In addition, upon left-button-up, the mouse pointer has been snapped to the OK button. This position is far enough away from the point at which the left-button-down event occurred (upon the block), that a connector is deemed to have been intended: If the distance is very small then a connector would be judged to have not been intended by the user. As a result the connector is drawn, although erroneously.

To avoid this problem, the properties for the ConstantBlockDialog, IDD_CONSTANT_BLK_DLG resource, need to be changed. If the user navigates to the ResourceView and invokes the properties dialog for the OK button on the IDD_CONSTANT_BLK_DLG resource, then the “Default button” check box will be visibly selected, as shown in Figure 9.4. If this is unchecked, then double-clicking on the block on the palette will not result in a connector being unintentionally drawn.