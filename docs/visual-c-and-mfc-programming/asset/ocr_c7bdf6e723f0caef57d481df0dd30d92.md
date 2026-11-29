![](bbox=[0.29, 0.09, 0.47, 0.23])

+   23. To save the icon, click the system Close button [X] of the window that is displaying the icon

+   24. Change the Exercise.cpp file as follows:

```
```cpp
#include <afxwin.h>
#include "ResourceDlg.h"

class CResApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        Create(NULL, "Resources Fundamentals");
    }
};

BOOL CResApp::InitInstance()
{
    m_pMainWnd = new CResFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CResApp theApp;
```
```

+   25. Test the application:

![](bbox=[0.29, 0.7, 0.69, 0.9])