automatically enters some class values for you. For example. Visual C++ has already chosen the CDHtmlDialog class for you in the Base Class field. However, we'll want to use the straight CDialog class for this example.

![](bbox=[0.2734, 0.1523, 0.7051, 0.375])

**Note** In most cases, you'll create a new class for a dialog. About the only time you'd choose to add a dialog to an existing class is if that class natively supports dialogs and doesn't have one assigned to it. For example, if you had previously created a CDialog class derivative and hadn't assigned a dialog to it, you could use this method to do so.

+   4. Select CDialog in the Base Class field. Type **CNewThreadDlg** in the Name field, then click Finish. (Normally, you'd also need to make a choice about adding automation support to the dialog, but it's not required in this case.) Visual C++ will add the new class for you.

It's time to add the new dialog to the CUIThread class. The first thing we'll need to do is add two entries to the UIThread.h file. Then, you'll need to create a variable the class can use to access the dialog. Both of these additions appear in bold type in Listing 3-2.

# Listing 3-2

```
// Include support for the New Thread Dialog
#include "NewThreadDlg.H"

#pragma once

// CUIThread

class CUIThread : public CWinThread
{
    DECLARE_DYNCREATE(CUIThread)

protected:
```