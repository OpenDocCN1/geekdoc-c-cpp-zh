```
void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    //ShowWindow(SW_SHOW);
}
```

```
void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);

    // TODO: Add your message handler code here
    switch( nState )
    {
    case WA_ACTIVE :
        MessageBox("This window has been activated, without the mouse!");
        break;
    case WA_INACTIVE:
        MessageBox("This window has been deactivated and cannot be changed now!");
        break;
    case WA_CLICKACTIVE:
        MessageBox("This window has been activated using the mouse!!!");
        break;
    }
}
```

```
BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}
```

```
CExerciseApp theApp;
```

+   2.  Test the application. While it is displaying, open Notepad
+   3.  Display each window using the mouse. Then activate your window using Alt+Tab